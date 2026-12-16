# Operations

- [Upgrades](#upgrades)
  - [Before you upgrade](#before-you-upgrade)
  - [Run the upgrade](#run-the-upgrade)
  - [After the upgrade](#after-the-upgrade)
  - [If the upgrade fails](#if-the-upgrade-fails)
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
  - [Choose a strategy](#choose-a-strategy)
  - [Replicate stateful components](#replicate-stateful-components)
  - [Prepare the recovery site](#prepare-the-recovery-site)
  - [Restore procedure](#restore-procedure)
  - [Run a recovery drill](#run-a-recovery-drill)
- [Removing IDV](#removing-idv)

This section covers day-to-day operations of a production IDV deployment, including upgrades, scaling, health checks, backups, disaster recovery, and removal.

## Upgrades

Keep `values.yaml` in version control and always pass the same file.

> **Important**
>
> Take a backup before every upgrade. If an upgrade goes wrong, restore from that backup. Do not use `helm rollback`.
> See [If the upgrade fails](#if-the-upgrade-fails).

### Before you upgrade

Complete this checklist on every environment, including test environments:

- [ ] **Read the release notes** for the target version, and the chart's
  [upgrade notes](../../charts/idv/README.md#upgrading-from-1x-to-2x-idv-310) if you change the chart's major version.
- [ ] **Pin both versions.** Set `image.tag` to a specific application version, and pass `--version` with
  a specific chart version. Without `--version`, `helm upgrade` installs the latest chart. Without
  `image.tag`, the chart installs the application version it was released with. In either case the
  version can change unexpectedly.
- [ ] **Check that the current installation is healthy.** See [Check Health](#check-health).
- [ ] **Record the current versions.** Run the commands below and keep the output with your backup. You need these versions to restore.

  ```bash
  helm list -n regula-idv
  helm get values idv -n regula-idv > values-before-upgrade.yaml
  ```

- [ ] **Back up** the database, object storage, Secrets, and `values.yaml`. Stop IDV while you back up, so that the database and storage backups match. See
  [Back up before every upgrade](#back-up-before-every-upgrade).
- [ ] **Confirm that you can restore the backup.** An untested backup is not a recovery plan.
- [ ] **Preview the change** with `helm template` and compare it with your current configuration.
- [ ] **Plan a maintenance window.** Any configuration change restarts all services, because they share one configuration. Some upgrades also replace Deployments, which causes a short outage. For example, the upgrade to 3.10 makes `backoffice` unavailable for about 20 seconds.

### Run the upgrade

```bash
helm repo update
helm upgrade idv regulaforensics/idv \
  --namespace regula-idv \
  --version <chart-version> \
  -f values.yaml \
  --wait --timeout 10m
```

### After the upgrade

Check that the pods are running and the health endpoint responds. See [Check Health](#check-health). Then sign in
and open a recent verification session to confirm that stored data is readable.

### If the upgrade fails

Regula does not recommend rolling back with `helm rollback`. It changes the chart and image version, but it does not
undo changes the newer version already made to your data. For example, the 3.10 upgrade moves some settings into the platform database.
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

IDV itself stores nothing. Back up what it depends on. You are responsible for backups, because the databases and storage run in your infrastructure.

### What to back up

| What | Why |
|---|---|
| Database (MongoDB) | Stores IDV records. Encrypt backups to protect data |
| Object storage | Stores images, documents, and other persistent files |
| Encryption key (Fernet key) | Required to decrypt data restored from a database backup. Store it separately from the database backup |
| Kubernetes Secrets | `idv-secrets` (credentials and the encryption key), the license Secret, and TLS certificates. Keep them in a secrets vault. You cannot recreate them from the chart |
| `values.yaml` | Contains the configuration needed to recreate the deployment |
| Chart and application versions | A backup must be restored with the version that wrote it. Record them with every backup (`helm list -n regula-idv`) |
| `docreader` and `faceapi` data | If you run these services, back up their databases and storage as well. For example, Face API stores liveness and search data in PostgreSQL and Milvus. See the [`faceapi`](../../charts/faceapi/README.md) chart |

Search indexes (OpenSearch or MongoDB Atlas) can be rebuilt, so backing them up is optional. Message broker contents are not part of the backup. If you manage the broker yourself, export its definitions (users, virtual hosts, and policies) so you can recreate it.

> **Important**
>
> A database backup and its encryption key are required together for recovery. Store both securely and regularly verify that you can restore them.

The database and the object storage belong together: database records point to files in storage. Always restore them as one set, taken as close in time as possible. Use your platform's tools, such as MongoDB Atlas backups or `mongodump`, and bucket versioning or replication for object storage.

While IDV is running, the two backups cannot be taken at exactly the same moment. Verifications create new data, and the `cleanSessions` scheduled job deletes old data. A restored database can then point to files that the storage backup no longer has. For routine backups, keep the gap between the two as short as you can, and use point-in-time recovery or bucket versioning so that you can restore both to the same timestamp. For the backup before an upgrade, stop IDV first, as described below.

### Back up before every upgrade

Before each upgrade, take a fresh backup of the database and the object storage, and copy the Secrets, `values.yaml`, and the
versions from `helm list`. This backup is your way back if the upgrade fails. See [Upgrades](#upgrades).

To get a consistent backup, stop IDV from changing data while you back up. Do this inside your maintenance window:

1. Note the current replica counts:

   ```bash
   kubectl get deploy -n regula-idv -l app.kubernetes.io/name=idv
   ```

2. Scale all IDV services down. This includes the `scheduler`, so that no scheduled job runs during the backup:

   ```bash
   kubectl scale deploy -n regula-idv -l app.kubernetes.io/name=idv --replicas=0
   ```

   If you use KEDA, pause the scaled object first, or it can scale the service back up. If you use the CPU and memory autoscaler, it stays inactive while a Deployment has zero replicas.

3. Back up the database and the object storage, and confirm that both backups completed.
4. Run the upgrade. See [Upgrades](#upgrades). Then check that every service runs with the replica count you noted. Scale up any service that is still at zero, and resume any paused scaled object.

If you cannot stop IDV, take the backup online as described above, and accept that some recent data may be missing from the restored set.

### Test your restore

Regularly restore a backup into a separate environment and confirm that you can sign in and open stored sessions.

> **Warning**
>
> Never point a test environment at your production database, storage bucket, or message broker. IDV runs scheduled jobs, such as `cleanSessions`, that change or delete data.

## Disaster Recovery

IDV is deployed in your own infrastructure, so you are responsible for setting up disaster recovery. IDV is not cloud-native, so recovery is implemented at the infrastructure level. The appropriate approach depends on your recovery objectives, budget, and operational capacity.

Set your recovery time objective (RTO) and recovery point objective (RPO) first. Then choose a strategy that meets them. The trade-offs are covered in the [platform disaster recovery guide](https://docs.regulaforensics.com/develop/idv/administration/disaster-recovery/).

### Choose a strategy

| Strategy | What runs at the recovery site | Recovery time | Cost and effort |
|---|---|---|---|
| Backup and restore | Nothing. You rebuild from backups | Longest. Can take hours or days | Lowest |
| Pilot light | Replicated data stores only. IDV services stay off until needed | Faster than backup and restore | Medium |
| Warm standby | Replicated data stores and a reduced IDV deployment that you scale up | Fastest | Highest, and the most complex to run |

If your budget is limited, start with backup and restore, and move to pilot light or warm standby later.

### Replicate stateful components

For pilot light and warm standby, replicate the following between the primary and recovery sites:

- **MongoDB:** use replica sets, or MongoDB Atlas.
- **Object storage:** use your provider's native replication (Amazon S3, MinIO, Azure Blob Storage, or Google Cloud Storage).
- **Search store:** OpenSearch and MongoDB Atlas have built-in replication. Indexes can be rebuilt, so replicating them is optional, but it shortens recovery.
- **Message broker:** enable RabbitMQ clustering or federation.
- **Document Reader and Face API:** include `docreader` and `faceapi` and their data stores in the plan. IDV needs at least one of them for verification.

Frontoffice (Public Preview), Backoffice, and Workflow support horizontal scaling, so they can run several instances behind a load balancer. Audit and Indexer do not scale out, but they can run idle at the recovery site. Scheduler is designed to run as a single instance, and multiple instances make each scheduled job run more than once. Run it against only one copy of the data at a time. At a recovery site, keep it switched off with `scheduler.replicas: 0` until you fail over, and switch it off on the failed site before you fail back. If you plan a multi-site setup that differs from this, confirm it with Regula.

### Prepare the recovery site

Keep these ready at the recovery site. Without them, restored data is unusable:

- [ ] **The encryption key.** Without it, encrypted data cannot be read. Keep a copy outside the primary site.
- [ ] **Secrets:** `idv-secrets`, the license Secret, and TLS certificates. Make sure your license covers the recovery site. If you are not sure, contact Regula.
- [ ] **`values.yaml`** and the chart and application versions that match your latest backup.
- [ ] **The same public address.** `config.baseUrl` must be the address users open. Plan how DNS or the load balancer moves to the recovery site. Otherwise QR codes, emails, and sign-in redirects point to the failed site.
- [ ] **Network access** from the recovery cluster to the database, storage, broker, `docreader`, and `faceapi`.

### Restore procedure

Use this order when you rebuild IDV from backups or fail over to a recovery site. Keep the `scheduler` switched off until step 5. Its scheduled jobs change and delete data, and they must not run against data that is only partly restored.

1. If IDV is running against the data you are about to replace, stop it first:

   ```bash
   kubectl scale deploy -n regula-idv -l app.kubernetes.io/name=idv --replicas=0
   ```

2. Restore or promote the database and the object storage from the same backup set. If you use the search store, restore it or plan to rebuild it. Restore the Secrets, including the encryption key.
3. Install IDV with the chart and application versions recorded with the backup, using the saved `values.yaml`. Install with the Scheduler switched off:

   ```bash
   helm install idv regulaforensics/idv \
     --namespace regula-idv \
     --version <chart-version> \
     -f values.yaml \
     --set scheduler.replicas=0 \
     --wait --timeout 10m
   ```

   If the release already exists, use `helm upgrade` with the same options instead.

4. Check the pods and the health endpoint. See [Check Health](#check-health). Scale up any service that is still at zero, except the Scheduler, which you switch on in step 5. Then sign in and open a recent session to confirm that data is readable.
5. Switch the Scheduler on, only on the active site. Remove `--set scheduler.replicas=0` from your next `helm upgrade`, or run `kubectl scale deploy/idv-scheduler -n regula-idv --replicas=1`. Then move user traffic by switching DNS or the load balancer.
6. If search is enabled, check that search returns results. The Indexer builds the indexes (see [Integrations](04-integrations.md#indexer)). If you did not restore the search store and search stays empty, contact Regula support for how to rebuild the indexes.

Do not upgrade the application version during recovery. Restore first, then upgrade as a separate step.

### Run a recovery drill

Run a recovery drill at least once a year, and after major changes to your infrastructure. Measure how long recovery takes and compare it with your RTO. Fix the gaps in this procedure before a real incident.

## Removing IDV

```bash
helm uninstall idv -n regula-idv
```
The command removes the IDV application resources but does not delete your Secrets and the volumes (PersistentVolumeClaims) of the bundled dependencies. Deleting the namespace removes them so
**make sure the encryption key is saved elsewhere first.**

The command removes the IDV application resources but does not delete data stored in external object storage.

---

Disaster recovery guidance summarised from the
[Regula IDV disaster recovery documentation](https://docs.regulaforensics.com/develop/idv/administration/disaster-recovery/).
