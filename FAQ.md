# Backups

_Q: How does Velero handle multiple backups schedules at the same time? Does it start them concurrently or queue them?_

A: Velero queues them. We are starting work on making the process of backing up and restoring concurrent. This work can be tracked here: https://github.com/vmware-tanzu/velero/issues/487.

_Q: Does Velero allow for zero RPO DR?_

No. At best you can only restore from the latest existing backup. To accomplish 0 RPO, we would need to be watching for changes in resources and backing them up continuously. We can, however, deliver on constant RPO through the use of a schedule. Example: if some app can tolerate 1h worth of data loss, then they can backup every hour by creating a schedule.

## Selective backup/restore
_Q: Does creating backups with a selector make a backup of the entire namespaces + contents?_

A: If you're using a selector, it will only include the items that match the selector. If those items get passed to plugins that return additional items, those items get included too. If you want to get the full namespace, I would suggest using `--include-namespaces`

## Atomic backups

_Does Velero handle backups atomically?_

A: Cluster backups are not strictly atomic. If Kubernetes objects are being created or edited at the time of backup, they might not be included in the backup. The odds of capturing inconsistent information are low, but it is possible. See [how Velero works](https://velero.io/docs/master/how-velero-works/#on-demand-backups) for more info.

_Q: Does Velero handle coordinated/atomic snapshots of n number of PVs that backs a clustered resource (ie: statefulset for a DB)?_

A: Not yet. We are having a discussion about this on this issue: https://github.com/vmware-tanzu/velero/issues/505.

_Q: Is it possible to create an atomic backup using restic?_

A: Not by default, you have to [fsFreeze](http://manpages.courier-mta.org/htmlman8/fsfreeze.8.html) with pre/post hook.

# Restic

_Q: Is there a way to make incremental backups using restic?_

A: restic itself will manage deduplication and making volume backups incremental, but Velero does not expose any configuration options to manage that behavior at the moment.

# Plugins

## AWs

_Q: Hi--I'm using Velero v1.4.0  with the AWS plugin. After scheduled backups run, I'm getting this error for two volumes on the cluster:
ConcurrentSnapshotLimitExceeded: Maximum allowed in-progress snapshots for a single volume exceeded._

A: If Velero triggers a persistent volume snapshot, it uses the storage provider API. In AWS, if a snapshot is triggered, the API function returns immediately, but the snapshot creating process might still be running in the background on AWS side.
All AWS snapshots which are not finished yet get the label pending . You can only have 5 snapshots with this label at a time. The next one will run into the error you mentioned. So, in your case, you could lower the schedule frequency, to give the snapshots more time to finish on AWS side. You can find more details here, in section "Considerations": https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-snapshot.html