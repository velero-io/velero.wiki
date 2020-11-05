# Backups

**_Q: How does Velero handle multiple backups schedules at the same time? Does it start them concurrently or queue them?_**

A: Velero queues them. We are starting work on making the process of backing up and restoring concurrent. This work can be tracked here: https://github.com/vmware-tanzu/velero/issues/487.

**_Q: Does Velero allow for zero RPO DR?_**

No. At best you can only restore from the latest existing backup. To accomplish 0 RPO, we would need to be watching for changes in resources and backing them up continuously.

**_Q: When is it appropriate to use Velero instead of etcd's built in backup/restore?_**

A: Etcd's backup/restore tooling is good for recovering from data loss in a single etcd cluster. For
example, it is a good idea to take a backup of etcd prior to upgrading etcd itself. For more
sophisticated management of your Kubernetes cluster backups and restores, we feel that Velero is
generally a better approach. It gives you the ability to throw away an unstable cluster and restore
your Kubernetes resources and data into a new cluster, which you can't do easily just by backing up
and restoring etcd.

Examples of cases where Velero is useful:

* you don't have access to etcd (e.g. you're running on GKE)
* backing up both Kubernetes resources and persistent volume state
* cluster migrations
* backing up a subset of your Kubernetes resources
* backing up Kubernetes resources that are stored across multiple etcd clusters (for example if you
  run a custom apiserver)

**_Q: Will Velero restore my Kubernetes resources exactly the way they were before?_**

A: Yes, with some exceptions. For example, when Velero restores pods it deletes the `nodeName` from the
pod so that it can be scheduled onto a new node. You can see some more examples of the differences
in [pod_action.go](https://github.com/vmware-tanzu/velero/blob/main/pkg/restore/pod_action.go)

**_Q: I'm using Velero in multiple clusters. Should I use the same bucket to store all of my backups?_**

A: We **strongly** recommend that each Velero instance use a distinct bucket/prefix combination to store backups.
Having multiple Velero instances write backups to the same  bucket/prefix combination can lead to numerous 
problems - failed backups, overwritten backups, inadvertently deleted backups, etc., all of which can be 
avoided by using a separate bucket + prefix per Velero instance. 

It's fine to have multiple Velero instances back up to the same bucket if each instance uses its own
prefix within the bucket. This can be configured in your `BackupStorageLocation`, by setting the 
`spec.objectStorage.prefix` field. It's also fine to use a distinct bucket for each Velero instance, 
and not to use prefixes at all.

Related to this, if you need to restore a backup that was created in cluster A into cluster B, you may 
configure cluster B with a backup storage location that points to cluster A's bucket/prefix. If you do
this, you should configure the storage location pointing to cluster A's bucket/prefix in `ReadOnly` mode
via the `--access-mode=ReadOnly` flag on the `velero backup-location create` command. This will ensure no
new backups are created from Cluster B in Cluster A's bucket/prefix, and no existing backups are deleted
or overwritten.

**_Q: We use K8s on prem. Is it possible to use Velero to backup an on prem K8s cluster to NFS or some other PV we have?_**

A: Currently Velero can't write the Kubernetes YAML directly to a file system. You'd need an object storage API, like [MinIO](https://github.com/minio/minio), in front of it. You can see an example deployment using MinIO here: https://github.com/heptio/velero/blob/master/examples/minio/00-minio-deployment.yaml

**_Q: Does velero need cluster-admin level access?_**

A: This depends on what you're backing up. Velero needs cluster-admin access to get PVs or any other cluster-scoped objects. It needs read access for taking backups and write access for restores.

**_Q: Can I use Velero to backup a cluster on GKE and then restore those resources on a cluster from a different provider_**

A: Yes, with some limitations. https://velero.io/docs/latest/migration-case/ has some details. If you have persistent volume data to migrate, you need to use Velero’s restic integration to migrate it (https://velero.io/docs/latest/restic/). Also, if there are any provider-specific configurations (usually around storage/networking), you might have to modify those by hand or write plugins to modify them.

## Selective backup/restore
**_Q: Does creating backups with a selector make a backup of the entire namespaces + contents?_**

A: If you're using a selector, it will only include the items that match the selector. If those items get passed to plugins that return additional items, those items get included too. If you want to get the full namespace, I would suggest using `--include-namespaces`

## Atomic backups

**_Does Velero handle backups atomically?_**

A: Cluster backups are not strictly atomic. If Kubernetes objects are being created or edited at the time of backup, they might not be included in the backup. The odds of capturing inconsistent information are low, but it is possible. See [how Velero works](https://velero.io/docs/master/how-velero-works/#on-demand-backups) for more info.

**_Q: Does Velero handle coordinated/atomic snapshots of n number of PVs that backs a clustered resource (ie: statefulset for a DB)?_**

A: Not yet. We are having a discussion about this on this issue: https://github.com/vmware-tanzu/velero/issues/505.

**_Q: Is it possible to create an atomic backup using restic?_**

A: Not by default, you have to [fsFreeze](http://manpages.courier-mta.org/htmlman8/fsfreeze.8.html) with pre/post hook.

# Restic

**_Q: Is there a way to make incremental backups using restic?_**

A: restic itself will manage deduplication and making volume backups incremental, but Velero does not expose any configuration options to manage that behavior at the moment.

**_Q: Why does Velero/restic not support hostPath volumes?_**

A: Velero’s restic daemonset uses a hostPath mount of `/var/lib/kubelet/pods` to get access to pods’ volume mounts. If a pod is using a hostPath mount, it won’t be mounted under that directory, so Velero isn’t able to access it.

# Plugins

## AWS

**_Q: Hi--I'm using Velero v1.4.0  with the AWS plugin. After scheduled backups run, I'm getting this error for two volumes on the cluster:
ConcurrentSnapshotLimitExceeded: Maximum allowed in-progress snapshots for a single volume exceeded._**

A: If Velero triggers a persistent volume snapshot, it uses the storage provider API. In AWS, if a snapshot is triggered, the API function returns immediately, but the snapshot creating process might still be running in the background on AWS side.
All AWS snapshots which are not finished yet get the label pending . You can only have 5 snapshots with this label at a time. The next one will run into the error you mentioned. So, in your case, you could lower the schedule frequency, to give the snapshots more time to finish on AWS side. You can find more details here, in section "Considerations": https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-snapshot.html