

## Restic

_Q: Is there a way to make incremental backups using restic?_

A: restic itself will manage deduplication and making volume backups incremental, but Velero does not expose any configuration options to manage that behavior at the moment.