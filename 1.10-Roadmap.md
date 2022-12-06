Timeline

* **Feature Freeze**: Sep 14
* **FC**: Oct 24 
* **RC1**: Nov 11
* **RC2**: Nov 25
* **GA**: Nov 29

## Major Features

**Kopia integration**: 
* Design: https://github.com/vmware-tanzu/velero/pull/4926
* Dev Epic:https://github.com/vmware-tanzu/velero/issues/5050 

**New versions of plugins**:  
* Finish the refactor: https://github.com/vmware-tanzu/velero/pull/4943
* New versions of plugins to be proposed by Phuong and Scott
> * https://github.com/vmware-tanzu/velero/pull/3355
> * https://github.com/vmware-tanzu/velero/blob/main/design/wait-for-additional-items.md


**Add credentials for VSL**: https://github.com/vmware-tanzu/velero/pull/4864

## Design work
**Datamover** (P0): - not fully done in v1.10
* https://github.com/vmware-tanzu/velero/pull/4768
* https://github.com/vmware-tanzu/velero/pull/5108

**Concurrent backup/restore** (P1) https://github.com/vmware-tanzu/velero/issues/487

## Refactor
**Re-write the controllers using kubebuilder v3**:
* Refactor BackupSync controller: https://github.com/vmware-tanzu/velero/issues/5022
* Refactor GC controller: https://github.com/vmware-tanzu/velero/issues/5023
* Refactor ResticRepositoryEnsureer: https://github.com/vmware-tanzu/velero/issues/5024
* Refactor VolumeSnapshotLocation CRD: https://github.com/vmware-tanzu/velero/issues/5025

_Opportunistic:_
* Refactor Backup controller: https://github.com/vmware-tanzu/velero/issues/5026
* Refactor Restore controller: https://github.com/vmware-tanzu/velero/issues/5027

## Test Enhancement:
* Add migration test to E2E test suite: https://github.com/vmware-tanzu/velero/issues/4791

***

* **v1.10 issue list**: https://github.com/vmware-tanzu/velero/issues?q=is%3Aissue+milestone%3A1.10+
* **v1.10 candidates** (will be removed by feature freeze): https://github.com/vmware-tanzu/velero/issues?q=+label%3A1.10-candidate+
