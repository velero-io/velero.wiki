
## Selective backup/restore
_Q: Does creating backups with a selector make a backup of the entire namespaces + contents?_

A: If you're using a selector, it will only include the items that match the selector. If those items get passed to plugins that return additional items, those items get included too. If you want to get the full namespace, I would suggest using `--include-namespaces`



## Restic

_Q: Is there a way to make incremental backups using restic?_

A: restic itself will manage deduplication and making volume backups incremental, but Velero does not expose any configuration options to manage that behavior at the moment.