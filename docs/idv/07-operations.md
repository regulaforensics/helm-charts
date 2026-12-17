# Operations

- [Upgrades](#upgrades)
  - [Before you upgrade](#before-you-upgrade)
  - [Run the upgrade](#run-upgrade)
  - [After the upgrade](#after-you-upgrade)
  - [If the upgrade fails](#if-upgrade-fails)
- [Scaling](#scaling)
  - [Automatic scaling on CPU and memory](#automatic-scaling-on-cpu-and-memory)
  - [Automatic scaling on queue length (KEDA)](#automatic-scaling-on-queue-length-keda)
- [Disruption Budgets](#disruption-budgets)
- [Check Health](#check-health)
- [Data Retention](#data-retention)
- [Backups](#backups)
  - [What to back up](#what-to-back-up)
  - [Back up before every upgrade](#back-up-before-every-upgrade)
  - [Test your restore](#test-your-restore)
- [Disaster Recovery](#disaster-recovery)
  - [Choose a strategy](#choose-strategy)
  - [Replicate stateful components](#replicate-stateful-components)
  - [Prepare the recovery site](#prepare-recovery-site)
  - [Restore procedure](#restore-procedure)
  - [Run a recovery drill](#run-recovery-drill)
- [Removing IDV](#removing-idv)

This section covers day-to-day operations of a production IDV deployment, including upgrades, scaling, health checks, backups, disaster recovery, and removal.

## Upgrades

Keep `values.yaml` in version control and always pass the same file.

> **Important**
>
> Take a backup before every upgrade. If an upgrade goes wrong, restore from that backup. Do not use `helm rollback`.
> See [If upgrade fails](#if-upgrade-fails).

### Before you upgrade

Complete this checklist on every environment, including test environments:

- [ ] **Read the release notes** for the target version, and the chart's
  [upgrade notes](../../charts/idv/README.md#upgrading-from-1x-to-2x-idv-310) if you change the chart's major version.
- [ ] **Pin the application and chart versions.** Set `image.tag` to a specific application version, and pass `--version` with
  a specific chart version. Without `--version`, `helm upgrade` installs the latest chart. Without
  `image.tag`, the chart installs the application version it was released with. In either case, the
  version can change unexpectedly.
- [ ] **Check that the current installation is healthy.** See [Check Health](#check-health).
- [ ] **Record the current versions and configuration.** Run the following commands and keep the output with your backup. You will need this information to restore the previous installation.

  ```bash
  helm list -n regula-idv
  helm get values idv -n regula-idv > values-before-upgrade.yaml
  ```

- [ ] **Back up the current installation.** Create backups of the database, object storage, Secrets, and `values.yaml`. Stop IDV while you back up, so that the database and storage backups match. See [Back up before every upgrade](#back-up-before-every-upgrade).
- [ ] **Verify that you can restore the backup.** Make sure the restore procedure has been tested before proceeding with the upgrade.
- [ ] **Preview the changes** with `helm template` and compare it with your current configuration.
- [ ] **Plan a maintenance window.** Any configuration change restarts all services, because they share one configuration. Some upgrades also replace Deployments, which causes temporary service unavailability. For example, upgrading to IDV Platform 3.10 makes `backoffice` unavailable for about 20 seconds.

### Run upgrade

```bash
helm repo update
helm upgrade idv regulaforensics/idv \
  --namespace regula-idv \
  --version <chart-version> \
  -f values.yaml \
  --wait --timeout 10m
```

### After you upgrade

Check that the pods are running and the health endpoint responds. See [Check Health](#check-health). Then sign in
and open a recent verification session to confirm that stored data is readable.

### If upgrade fails

Regula does not recommend rolling back with `helm rollback`. It restores the previous chart and application image versions, but data changes made by the newer version remain in effect. For example, the upgrade to 3.10 moves some settings into the Platform database.
The older version might not be able to use data written by a newer one, and a rollback cannot restore data if the encryption key was changed.

Instead:

1. **Stop.** Do not run further upgrades or rollbacks, and do not delete the database, the storage bucket, or the namespace.
2. **Collect diagnostics** and [contact Regula support](08-troubleshooting.md#information-to-share-with-support). Add the output of `helm history idv -n regula-idv` and `helm status idv -n regula-idv`.
3. **If you need to return to the previous version, restore from your pre-upgrade backup.** Follow the [restore procedure](#restore-procedure), and install the chart and application versions you recorded before the upgrade.

If the application is not working because of a configuration mistake and the data is not affected, you can correct `values.yaml` and run `helm upgrade` again.

## Scaling

Frontoffice (Public Preview), Backoffice, and Workflow support horizontal scaling. Scheduler, Audit, and Indexer are designed to run as single instances and should not be scaled out. Running multiple `scheduler` replicas causes each scheduled job to run multiple times.

Frontoffice is in Public Preview and is disabled by default. Enable it with `config.services.frontoffice.enabled: true`.

To configure a fixed number of replicas:

```yaml
frontoffice:
  replicas: 2
backoffice:
  replicas: 3
workflow:
  replicas: 4
```

### Automatic scaling on CPU and memory

```yaml
backoffice:
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 10
    targetCPUUtilizationPercentage: 70
    targetMemoryUtilizationPercentage: 80
```

Requires `metrics-server` in the cluster. Once enabled, the autoscaler controls the replica count and
`replicas` is ignored.

### Automatic scaling on queue length (KEDA)

KEDA is recommended for `workflow` when workload is driven by queue depth. Queue-based automatic scaling requires the KEDA operator and cannot be combined with the CPU and memory autoscaler described above. 

```yaml
workflow:
  autoscaling:
    enabled: true
    keda:
      enabled: true
      minReplicaCount: 2
      maxReplicaCount: 20
      triggers:
        - type: rabbitmq
          metadata:
            protocol: amqp
            queueName: workflow
            mode: QueueLength
            value: "50"
          authenticationRef:
            name: idv-workflow-keda-auth
      # Hold steady if the queue cannot be read, instead of scaling to nothing.
      fallback:
        failureThreshold: 3
        replicas: 2
```

Scale frontoffice (Public Preview) and backoffice based on request volume, and workflow based on queue length. See
[Integrations](04-integrations.md#metrics).

## Disruption Budgets

It's recommended to enable `podDisruptionBudget` in production environments to prevent Kubernetes from stopping all replicas of a service during maintenance:

```yaml
backoffice:
  podDisruptionBudget:
    enabled: true
    config:
      minAvailable: 1
```

Set `minAvailable` or `maxUnavailable`, never both. Only use these with two or more replicas. 
With a single replica, the budget blocks routine node maintenance entirely.

## Check Health

To check the status of the IDV services, run the commands as in the example:

```bash
kubectl get pods -n regula-idv
kubectl exec -n regula-idv deploy/idv-backoffice -- curl -sf localhost:8000/api/health
kubectl logs -n regula-idv deploy/idv-workflow --tail=100 -f
```

The `backoffice` provides a health endpoint. The application listens on port 8000 inside the container (default of `config.services.backoffice.port`).

For `workflow`, `scheduler`, `audit`, and `indexer` check the pod status and logs. For `workflow`, also check the queue length. The `--tail=100` option displays the last 100 log lines.

For more detailed logs, temporarily set the logging level to `DEBUG`:

```yaml
config:
  logging:
    level: DEBUG
```

Leave `console: true` and `file: false` so logs go to `kubectl logs` rather than inside the
container.

## Data Retention

By default, session data is kept indefinitely. If your organization has a data retention policy, configure the `cleanSessions` scheduled job to remove older session data. Also see
[Configuration](05-configuration.md#scheduled-clean-up-jobs).

## Backups

IDV Platform does not store persistent data itself but relies on external databases and storage services. Back up what it depends on. You are responsible for backups as the databases and storage run in your infrastructure.

### What to back up

| What | Why |
|---|---|
| **Database (MongoDB)** | Stores IDV records. You should encrypt backups to protect data. |
| **Object storage** | Stores images, documents, and other persistent files. |
| **Encryption key (Fernet key)** | Required to decrypt data restored from a database backup. You should store it separately from the database backup. |
| **Kubernetes Secrets** | `idv-secrets` (credentials and the encryption key), the license Secret, and TLS certificates. Keep them in a secrets vault. You cannot recreate them from the chart. |
| `values.yaml` | Contains the configuration needed to recreate the deployment. |
| Chart and application versions | A backup must be restored with the version that wrote it. You should record them with every backup (`helm list -n regula-idv`). |
| `docreader` and `faceapi` data | If you run these services, back up their databases and storage as well. For example, Face API stores liveness and search data in PostgreSQL and Milvus. See the [`faceapi`](../../charts/faceapi/README.md) chart. |

Search indexes (OpenSearch or MongoDB Atlas) can be rebuilt, so backing them up is optional. Message broker contents are not part of the backup. If you manage the broker yourself, export its definitions (users, virtual hosts, and policies) so you can recreate it.

> **Important**
>
> A database backup and its encryption key are required together for recovery. Store both securely and regularly verify that you can restore them.

The database and the object storage belong together: database records point to files in storage. Always restore them as one set, taken as close in time as possible. Use your platform's tools, such as MongoDB Atlas backups or `mongodump`, and bucket versioning or replication for object storage.

While IDV is running, the two backups cannot be taken at exactly the same moment. Verifications create new data, and the `cleanSessions` scheduled job deletes old data. A restored database can then point to files that the storage backup no longer has. For routine backups, keep the gap between the two as short as you can, and use point-in-time recovery or bucket versioning so that you can restore both to the same timestamp. For the backup before an upgrade, stop IDV first, as described below.

### Back up before every upgrade

Before each upgrade, create new backups of the database and object storage, save copies of the Secrets and `values.yaml`, and record the current chart and application versions using `helm list`.

You will need these backups, configuration files, and version information to restore the previous installation if the upgrade fails. See [Upgrades](#upgrades).

To ensure backup consistency, prevent IDV Platform from modifying data during the backup process. Perform the following steps within your maintenance window:

1. Record the current replica counts:

   ```bash
   kubectl get deploy -n regula-idv -l app.kubernetes.io/name=idv
   ```

2. Scale down all IDV services to zero replicas, including `scheduler` to prevent scheduled jobs from running during the backup:

   ```bash
   kubectl scale deploy -n regula-idv -l app.kubernetes.io/name=idv --replicas=0
   ```

   If you use KEDA, pause the scaled object first, or it can scale the service back up. If you use the CPU and memory autoscaler, it remains inactive while a deployment has zero replicas.

3. Back up the database and the object storage, and verify that both backups completed.
4. Run the upgrade. See [Upgrades](#upgrades). After the upgrade, check that every service runs with the replica count you recorded. Scale up any service that still has zero replicas, and resume any paused scaled object.

If you cannot stop IDV, take the backup online as described above, and accept that some recent data may be missing from the restored set.

### Test your restore

Regularly restore a backup into a separate environment and verify that you can sign in and open stored sessions.

> **Warning**
>
> Never connect a test environment to your production database, storage bucket, or message broker. IDV Platform runs scheduled jobs, such as `cleanSessions`, that change or delete data.

## Disaster Recovery

IDV Platform is deployed in your own infrastructure, so you are responsible for setting up disaster recovery. IDV is not cloud-native, so recovery is implemented at the infrastructure level. The appropriate approach depends on your recovery objectives, budget, and operational capacity.

Set your recovery time objective (RTO) and recovery point objective (RPO) first. Then choose a strategy that meets them. The trade-offs are covered in the [Platform disaster recovery guide](https://docs.regulaforensics.com/develop/idv/administration/disaster-recovery/).

### Choose strategy

| Strategy | What runs at the recovery site | Recovery time | Cost and effort |
|---|---|---|---|
| **Backup and restore** | No running IDV deployment. The environment is rebuilt from backups. | Longest. Can take hours or days | Lowest |
| **Pilot light** | Replicated data stores only. IDV services are started when recovery is required. | Faster than backup and restore | Medium |
| **Warm standby** | Replicated data stores and a reduced IDV deployment that you scale up. | Fastest | Highest, and the most complex to run |

If your budget is limited, start with backup and restore, and move to pilot light or warm standby later.

### Replicate stateful components

For pilot light and warm standby, replicate the following between the primary and recovery sites:

- **MongoDB:** Use replica sets, or MongoDB Atlas.
- **Object storage:** Use your provider's native replication (Amazon S3, MinIO, Azure Blob Storage, or Google Cloud Storage).
- **Search store:** OpenSearch and MongoDB Atlas have built-in replication. Indexes can be rebuilt, so replicating them is optional, but it shortens recovery.
- **Message broker:** Enable RabbitMQ clustering or federation.
- **Document Reader and Face API:** Include `docreader` and `faceapi` and their data stores in the plan. IDV needs at least one of them for verification.

Frontoffice (Public Preview), Backoffice, and Workflow support horizontal scaling, so they can run several instances behind a load balancer. Audit and Indexer do not scale out, but they can run idle at the recovery site. Scheduler is designed to run as a single instance, and multiple instances make each scheduled job run more than once. Run it against only one copy of the data at a time. At a recovery site, keep it disabled with `scheduler.replicas: 0` until you fail over, and disable it on the failed site before you fail back. If you plan a multi-site setup that differs from this, confirm it with Regula.

### Prepare recovery site

Make sure the following resources and configurations are available at the recovery site to ensure successful recovery:

- [ ] **The encryption key.** Without it, encrypted data cannot be read. Keep a copy outside the primary site.
- [ ] **Secrets:** `idv-secrets`, the license Secret, and TLS certificates. Make sure your license covers the recovery site. If you are not sure, contact Regula.
- [ ] **Configuration and versions.** Keep a copy of **`values.yaml`** and record the chart and application versions that match your latest backup.
- [ ] **The same public address.** `config.baseUrl` must match the public address used to access IDV Platform. Plan how DNS or the load balancer moves to the recovery site. Otherwise, QR codes, links in emails, and sign-in redirects may continue to point to the unavailable primary site.
- [ ] **Network access** from the recovery cluster to the database, storage, broker, `docreader`, and `faceapi`.

### Restore procedure

Follow these steps to restore IDV Platform from backups or fail over to a recovery site. Keep the `scheduler` disabled until step 5. Its scheduled jobs change and delete data, and they must not run against data that is only partly restored.

1. If IDV Platform is currently using the database and object storage you are about to restore, stop all IDV services first:

   ```bash
   kubectl scale deploy -n regula-idv -l app.kubernetes.io/name=idv --replicas=0
   ```

   If you use KEDA, pause the scaled objects before scaling down the services. Verify that all IDV pods have terminated before you restore the data:

   ```bash
   kubectl get pods -n regula-idv -l app.kubernetes.io/name=idv
   ```

2. Restore or promote the database and the object storage from the same backup set. If you use the search store, restore it or plan to rebuild it. Restore the Secrets, including the encryption key.
3. Install IDV with the chart and application versions recorded with the backup, using the saved `values.yaml`. Keep scheduler disabled during installation:

   ```bash
   helm install idv regulaforensics/idv \
     --namespace regula-idv \
     --version <chart-version> \
     -f values.yaml \
     --set scheduler.replicas=0 \
     --wait --timeout 10m
   ```

   If the Helm release already exists, use `helm upgrade` with the same options instead.

4. Check the pods and the health endpoint. See [Check Health](#check-health). Scale up any service that still has zero replicas, except the Scheduler, which you enable at step 5. Then sign in and open a recent session to confirm that data is readable.
5. Enable `scheduler` only at the active production site. Set `scheduler.replicas` to `1` in `values.yaml`, remove `--set scheduler.replicas=0`, and run `helm upgrade` again. Alternatively, run the following command:

   ```bash
   kubectl scale deploy/idv-scheduler -n regula-idv --replicas=1
   ```

   If you use `kubectl scale`, also set `scheduler.replicas` to `1` in `values.yaml`. Otherwise, the next `helm upgrade` disables the Scheduler again.

   During failover, ensure that `scheduler` is disabled at the primary site to prevent duplicate execution of scheduled jobs and potential data conflicts. Then redirect user traffic to the recovery site by updating DNS or the load balancer configuration.

6. If search is enabled, check that search returns results. The Indexer builds the indexes (see [Integrations](04-integrations.md#indexer)). If you did not restore the search store and search returns no results, contact Regula support for how to rebuild the indexes.

Do not upgrade the application version during recovery. Restore first, then upgrade as a separate step.

### Run recovery drill

Run a recovery drill at least once a year, and after major changes to your infrastructure. Measure how long recovery takes and compare it with your RTO. Fix the gaps in this procedure before a real incident.

## Removing IDV

```bash
helm uninstall idv -n regula-idv
```
The command removes IDV application resources but does not delete your Secrets and the volumes (PersistentVolumeClaims) of the bundled dependencies. Deleting the namespace removes them so
**make sure the encryption key is saved elsewhere first.**

The command removes IDV application resources but does not delete data stored in external object storage.
