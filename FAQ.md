## AWS plugin

_Q: Hi--I'm using Velero v1.4.0  with the AWS plugin. After scheduled backups run, I'm getting this error for two volumes on the cluster:
ConcurrentSnapshotLimitExceeded: Maximum allowed in-progress snapshots for a single volume exceeded._

A: If Velero triggers a persistent volume snapshot, it uses the storage provider API. In AWS, if a snapshot is triggered, the API function returns immediately, but the snapshot creating process might still be running in the background on AWS side.
All AWS snapshots which are not finished yet get the label pending . You can only have 5 snapshots with this label at a time. The next one will run into the error you mentioned. So, in your case, you could lower the schedule frequency, to give the snapshots more time to finish on AWS side. You can find more details here, in section "Considerations": https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-creating-snapshot.html

## Selective backup/restore
_Q: Does creating backups with a selector make a backup of the entire namespaces + contents?_

A: If you're using a selector, it will only include the items that match the selector. If those items get passed to plugins that return additional items, those items get included too. If you want to get the full namespace, I would suggest using `--include-namespaces`



## Restic

_Q: Is there a way to make incremental backups using restic?_

A: restic itself will manage deduplication and making volume backups incremental, but Velero does not expose any configuration options to manage that behavior at the moment.