## TODO app

Create cluster `k3d cluster create --port 8082:30080@agent:0 -p 8081:80@loadbalancer --agents 2`

Deploy with `kubectl apply -f manifests`

### Deploy 

Deploy project namespace `kubectl apply -f ../namespaces/manifests`

Deploy pvc and pv `kubectl apply -f ../local_storage/manifests`

Deploy todo-app ingress `kubectl apply -f manifests`

Deploy todo app `kubectl apply -f todo-app/manifests`

Deploy todo backend `kubectl apply -f todo-backend/manifests`

Go to the Browser and type `http://localhost:8081/`

## 3.5. The project, step 14

### required pre instalations 
1. Create cluster `gcloud container clusters create dwk-cluster --zone=europe-north1-b --cluster-version=1.36 --disk-size=32 --num-nodes=4 --machine-type=e2-small`
2. Enable gateway `gcloud container clusters update dwk-cluster --location=europe-north1-b --gateway-api=standard`

### Deploy todo app using Kustomize
1. apply from /the_project `kubectl apply -k .`

## Exercise 3.9: DBaaS vs DIY

Comparison between using a managed database (**Google Cloud SQL for PostgreSQL**) and running
PostgreSQL ourselves inside the cluster (**StatefulSet + PersistentVolumeClaim**, the current setup
of this project).

### Initialization: required work and costs

| | DBaaS (Cloud SQL) | DIY (StatefulSet in GKE) |
|---|---|---|
| **Setup work** | Create the instance (console, `gcloud` or Terraform), create database and user, configure connectivity from GKE (private IP or Cloud SQL Auth Proxy sidecar) and IAM permissions. | Write StatefulSet, headless Service, Secret and `volumeClaimTemplates`. Deploy with the rest of the manifests (`kubectl apply -k`). |
| **Knowledge needed** | Mostly GCP: networking (VPC / private IP), IAM, Auth Proxy. | Kubernetes storage (StorageClass, PVC, StatefulSet behaviour) plus PostgreSQL configuration. |
| **Time to first working DB** | Instance provisioning takes several minutes; connectivity setup is the trickiest part. | Fast once manifests are written, and the same manifests also work locally (k3d). |
| **Initial cost** | A dedicated instance billed per hour whether it is used or not, plus storage. Each extra environment (e.g. one per branch) means another instance or at least another database. | No separate service: runs on the existing nodes, only the persistent disk is billed. Per-branch environments only cost a small disk each. |
| **Portability** | Tied to GCP. Locally you still need a different DB (e.g. a Postgres container). | Same manifests everywhere: local cluster, GKE, any other Kubernetes. |

### Maintenance

| | DBaaS (Cloud SQL) | DIY (StatefulSet in GKE) |
|---|---|---|
| **Updates and patches** | Minor version and OS patches are applied automatically during a configurable maintenance window. Major upgrades are a supported in-place operation. | Our responsibility: change the image tag and handle the rollout. Major upgrades need a manual `pg_dump`/`pg_upgrade` procedure. |
| **High availability** | One setting: regional (HA) instance with automatic failover. | Needs replication setup (streaming replicas, failover logic), realistically an operator such as CloudNativePG or Zalando. |
| **Scaling** | Change machine type or enable automatic storage increase from the console. | Edit resource requests/limits; disk expansion depends on the StorageClass (`allowVolumeExpansion`). |
| **Monitoring** | Built-in metrics, logs and query insights in Cloud Console. | Must be set up ourselves (e.g. Prometheus + postgres exporter, Grafana). |
| **Failure handling** | Google handles hardware/node failures. | If the node dies, the pod is rescheduled and the disk is reattached, which works but means downtime. Data corruption or misconfiguration is our problem. |
| **Ongoing cost** | Higher: instance runs 24/7, HA doubles the price. | Lower in money, higher in engineering time. |

### Backups

| | DBaaS (Cloud SQL) | DIY (StatefulSet in GKE) |
|---|---|---|
| **Method** | Automated daily backups and point-in-time recovery (PITR) via write-ahead logs, enabled with a checkbox. On-demand backups from console/CLI. | Has to be built: e.g. a CronJob running `pg_dump` and uploading to a Cloud Storage bucket, or CSI `VolumeSnapshot`s of the disk, or WAL archiving with a tool like pgBackRest / WAL-G. |
| **Restore** | A few clicks or one `gcloud` command, to the same or a new instance, including restoring to a specific point in time. | Manual: create a new pod/volume and run `pg_restore`/`psql`, or restore a snapshot into a new PVC. Must be tested to be trusted. |
| **Retention and storage** | Configurable retention, stored by Google. | We choose and manage the bucket, lifecycle rules and access permissions. |
| **Ease of use** | Very easy, works out of the box. | Flexible but requires work, and it is easy to end up without a working backup if nobody tests restores. |

### Pros and cons summary

**DBaaS (Cloud SQL)**

- ✅ Minimal operational work: patching, backups, PITR, HA and monitoring are built in
- ✅ Backups and restores are reliable and easy
- ✅ Better suited for production data
- ❌ More expensive, especially with many environments (one per branch)
- ❌ Vendor lock-in; local development needs a different setup
- ❌ Connectivity from GKE (private IP / Auth Proxy, IAM) adds setup complexity

**DIY (PostgreSQL StatefulSet)**

- ✅ Cheap: uses existing cluster resources, only disks are billed
- ✅ Portable: same manifests locally and in GKE, easy to spin up per-branch environments
- ✅ Full control over version and configuration
- ❌ We are responsible for upgrades, HA, monitoring and failures
- ❌ Backups must be designed, automated and tested by ourselves
- ❌ Requires more Kubernetes and PostgreSQL knowledge to run safely

### Conclusion

For this project, DIY is the better fit: the data is not critical, costs stay low, and the
per-branch environments from the previous exercises would get expensive with a separate Cloud SQL instance each. For a real production system with valuable data, Cloud SQL is usually worth the extra cost, because reliable backups, point-in-time recovery and HA come with almost no effort.

## Exercises 3.10. The project, step 18

- kubectl apply -f `the_project/manifest/cronjob-backup-todo.yaml`

## 3.12. The project, step 20

- check this route the_project/todo-backend/asessts/'3.12. The project, step 20.png'
