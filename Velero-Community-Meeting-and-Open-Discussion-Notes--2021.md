
# Dec 14, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Bridget McErlean (VMware)
- Scott Seago (Red Hat)
- 

### Status Updates - items working towards roadmap
- Dave
    - PRs for itemsnapshots.gz file in backup (will contain info on snapshots created by ItemSnapshotters), UploadProgress feature flag
    - This week, merging 
- Bridget
    - Working on Data Mover design doc (and Astrolabe CRD design)
### Discussion Topics
- Velero 1.8 FC targeted for Dec 20, 2021
- brito-rafa: https://github.com/vmware-tanzu/velero/pull/4083 added on design the option to skip plugin execution
# Dec 8, 2021
### Attendees
- Jiaolin Yang(VMware)
- Dave Smith-Uchida (VMware)
- Daniel Jiang (VMware)
- Wenkai Yin(VMware)
- Eleanor Millman (VMware)
- Xun Jiang (VMware)
- Danfeng Liu (VMware)
- Frankie Gold (VMware)
- Ming Qiu (VMware)

### Status Updates - items working towards roadmap
- Dave
    - PRs for refactoring action resolvers ([4410](https://github.com/vmware-tanzu/velero/pull/4410)), itemsnapshots.json.gz backup file ([4429](https://github.com/vmware-tanzu/velero/pull/4429)) and UploadProgressFeature ([4416](https://github.com/vmware-tanzu/velero/pull/4416))

- Daniel Jiang
    - Fixed issue([3516](https://github.com/vmware-tanzu/velero/issues/3516))
    - Bump up golang and depedencies for velero and AWS plugin
    - PR review
- Wenkai Yin
    - Upgrading golang and libraries used by Azure plugin
    - Submit PRs([4391](https://github.com/vmware-tanzu/velero/pull/4391), [4398](https://github.com/vmware-tanzu/velero/pull/4398)) to fix issues, but need to confirm with Nolan when he comes back from PTO
    
- Xun Jiang
    - Restic support for Velero Carvel package([2663](https://github.com/vmware-tanzu/community-edition/issues/2663))
    - Migrate Backup Sync Controller from code-generator to kubebuilder ([4423](https://github.com/vmware-tanzu/velero/pull/4423))
    - Migrate Pod Volume Restore Controller from code-generator to kubebuilder ([4134](https://github.com/vmware-tanzu/velero/issues/4134))
    - Bump up golang and depedencies for velero and GCP plugin
- Ming Qiu
    - Adjust e2e test structure([4386](https://github.com/vmware-tanzu/velero/pull/4386))
    - Add E2E test on resource filtering([4404](https://github.com/vmware-tanzu/velero/pull/4404))
- Danfeng Liu
    - Add Azure pipeline in nightly(WIP)
### Discussion Topics
- Discuss the design for pre-post backup/restore hook https://github.com/vmware-tanzu/velero/pull/4083
# Dec 1, 2021
### Attendees
### Status Updates - items working towards roadmap
### Discussion Topics
- Heads up: As we move to use kubebuilder v3 for the CRDs velero v1.8 will only work on k8s v1.16+
# Nov 24, 2021
### Attendees
- Wenkai Yin(VMware)
- Daniel Jiang(VMware)
- Dave Smith-Uchida (VMware)
- Eleanor Millman (VMware)
- Jiaolin Yang (Vmware)
- Xun Jiang(VMware)
- Danfeng Liu(VMware)
- Ming Qiu(VMware)
- Steven Ren(VMware)
### Status Updates - items working towards roadmap
- Wenkai Yin
    - Released v1.7.1-rc.1
    - CSI support for azure plugin - Done
    - The restored PVs cannot be deleted([#3470](https://github.com/vmware-tanzu/velero/issues/3470)) - [PR](https://github.com/vmware-tanzu/velero/pull/4391) submiited
    - Will to fix the issue [#4009](https://github.com/vmware-tanzu/velero/issues/4009): the backup cannot be deleted after the application uninstalled
- Daniel Jiang
    - CSI support for aws/gcp plugin - Done
    - Fixed minor issues
    - Working on issue[#3516](https://github.com/vmware-tanzu/velero/issues/3516)
- Dave
    - Working on upload progress monitoring PRs
    - Per-namespaec multi-tenancy draft
### Discussion Topics
- [Daniel](@reasonerjt): Discuss the finding in [#3516](https://github.com/vmware-tanzu/velero/issues/3516), wanna confirm if it looks like a bug in k8s?
- [Daniel](@reasonerjt): Heads up: As we move to use kubebuilder v3 for the CRDs velero v1.8 will only work on v1.16+
- [Dave] Draft proposal for per-namespace multi-tenancy PR (https://github.com/vmware-tanzu/velero/pull/4393)

# Nov 16, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Jonas Rosland (VMware)
- Frankie Gold (VMware)
- Scott Seago (Red Hat)
- Shubham Pampattiwar (Red Hat)
- Dylan Murray (Red Hat)

### Status Updates - items working towards roadmap
- Dave
    - ItemSnapshotter PR merge
    - Astrolabe code merges
- Bridget
    - Support (last week)
    - Astrolabe CRD prototype

### Discussion Topics
- OADP and Velero/K8s DP APIs (Dave)

### Contributor Shoutouts
- [@half-life666](https://github.com/half-life666): [Use factory.Namespace() to replace hardcoded velero namespace](https://github.com/vmware-tanzu/velero/pull/4346)
- [@alaypatel07](https://github.com/alaypatel07): [fix buggy pager func](https://github.com/vmware-tanzu/velero/pull/4306)
- [@kaovilai](https://github.com/kaovilai): [Region is not optional if `s3ForcePathStyle` is `true`](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/91)


# Nov 9, 2021
### Attendees
- Jonas Rosland (VMware)
- Daniel Jiang (VMware)
- Dave Smith-Uchida (VMware)
- Phuong Hoang (Dell-EMC)
- Bridget McErlean (VMware)
- Wenkai Yin (VMware)
- Jiaolin Yang (VMware)
- Frankie Gold (VMware)
- Danfeng Liu (VMware)
- Ming Qiu (VMware)
- Bruce Jiang (VMware)

### Status Updates - items working towards roadmap
- Daniel
    - CSI support for AWS driver (wanna discuss the issue regarding the way velero collects AZ)
    - Investigating the pre/post hook issue [4268](https://github.com/vmware-tanzu/velero/issues/4268)
- Dave 
    - Addressing PR comments
    - CAPI backup/restore investigation
    - Astrolabe demo
- Bridget
    - Had a sync with Phuong on plugin versioning
    - Working on Astrolabe CRD design
    - Submitted a PR to fix empty credential field in BSLs [4196](https://github.com/vmware-tanzu/velero/issues/4196)
- Wenkai Yin
    - CSI support for Azure plugin
    - Investigate the issue when backup/restore nodeport service [2308](https://github.com/vmware-tanzu/velero/issues/2308)
- Bruce Jiang
    - Migrating kubebuilder generated CRD API and controller code from kubebuilder V2 to V3

### Discussion Topics
- [Daniel](@reasonerjt): Discuss the issue regarding velero collecting AZ information of PV, and solution to it.
- [Frankie](@codegold79): Solution idea for [Velero should support incremental restores](https://github.com/vmware-tanzu/velero/issues/4066). This issue is similar to [RFE: option to delete & recreate objects that already exist when restoring](https://github.com/vmware-tanzu/velero/issues/469#issuecomment-397169369)
    - Frankie to continue discussion, and see if we can make this into an Epic once Eleanor is back
- Phuong: Any update of Vulnerabity issues (1.7.1)?

### Contributor Shoutouts
- [@codegold79](https://github.com/codegold79): [Namespace wildcard and empty string usage in Velero backup command regression cherry pick](https://github.com/vmware-tanzu/velero/pull/4316)
- [@alaypatel07](https://github.com/alaypatel07): [fix buggy pager func](https://github.com/vmware-tanzu/velero/pull/4306)
- [@codegold79](https://github.com/codegold79): [Namespace validation now allows asterisks used in namespace includes/excludes](https://github.com/vmware-tanzu/velero/pull/4250)
- [@kahirokunn](https://github.com/kahirokunn): [[velero] Since velero-plugin-for-csi and features=EnableCSI are required to enable velero-plugin-for-aws, I added them to the comments for clarity.](https://github.com/vmware-tanzu/helm-charts/pull/319)

# Nov 2, 2021
### Attendees
- Jonas Rosland (VMware)
- Dave Smith-Uchida (VMware)
- Bridget McErlean (VMware)
- Jesse Glick (CloudBees)
- Phuong N. Hoang (Dell-EMC)
- Scott Seago (Red Hat)
- Frankie Gold (VMware)

### Status Updates - items working towards roadmap
- Abigail McCarthy is back from parental leave!
- Beijing-time zone community meeting will follow the time there, not daylight savings time in the US
- Dave
    - Community support last week
    - Upload Progress testing
- Bridget
    - Working on Astrolabe CRD design with Dave
    - Had a sync meeting with Phuong to discuss next steps in plugin versioning
    - PR reviews

### Discussion Topics
- Phuong: items to add to plugin interface version 2
- jglick: status of cross-region/zone
    - broader discussion of [velero #2888](https://github.com/vmware-tanzu/velero/issues/2888) and Astrolabe

### Contributor Shoutouts
- [@codegold79](https://github.com/codegold79): [Restrict kubebuilder controllers to work only for objects in own Velero namespaces](https://github.com/vmware-tanzu/velero/pull/4251)
- [@danfengliu](https://github.com/danfengliu): [Update 1.8 roadmap for Technical health](https://github.com/vmware-tanzu/velero/pull/4240)
- [@eleanor-millman](https://github.com/eleanor-millman): [1.8 Roadmap](https://github.com/vmware-tanzu/velero/pull/4210)
- [@ErgiKame](https://github.com/ErgiKame): [[velero] Fixed indentation in yaml file that prevented chart deployment](https://github.com/vmware-tanzu/helm-charts/pull/317)
- [@damoon](https://github.com/damoon): [[velero] fixup! allow to specify your custom volume for /scratch folder for re…](https://github.com/vmware-tanzu/helm-charts/pull/316)
- [@sagor999](https://github.com/sagor999): [[velero] allow to specify your custom volume for /scratch folder for restic](https://github.com/vmware-tanzu/helm-charts/pull/314)
- [@sathieu](https://github.com/sathieu): [[velero] Follow istio naming convention](https://github.com/vmware-tanzu/helm-charts/pull/313)

# Oct 26, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Eleanor Millman (VMware)
- Wenkai Yin(VMware)
- Bridget McErlean (VMware)
- Frankie Gold (VMware)
- Scott Seago (Red Hat)
- Daniel Jiang (reasonerjt)
- Phuong N. Hoang (Dell-EMC)
- Ming Qiu (VMware)
- Bruce Jiang (VMware)
- Jiaolin Yang (VMware)

### Status Updates - items working towards roadmap
- Dave
    - ItemSnapshotter review
    - UploadProgress continuing
    - Support
- Wenkai Yin
    - Fix CVEs
    - Fix scheduled backup bug
    - Work on Azure plugin to suppport CSI volumes
- Daniel Jiang
    - Support
    - AWS plugin to support CSI volumes snapshot
    - Bump up to go1.17

### Discussion Topics
- [Eleanor] https://github.com/vmware-tanzu/velero/issues/4163
- [Eleanor] Velero version support and K8s version support
- [Frankie] BSL/backup cleanup design idea: https://github.com/vmware-tanzu/velero/issues/2082#issuecomment-949997723
- FYI, Velero doc writer returning soon
- Phuong: plugin versioning

# Oct 19, 2021
### Attendees
- Jonas Rosland (VMware)
- Scott Seago (Red Hat)
- Dave Smith-Uchida (VMware)
- Frankie Gold (VMware)


### Status Updates - items working towards roadmap
- Dave
    - Kubecon

### Discussion Topics
- ItemSnapshotter API PR (#4077) - no comments received, moving forward
- Kubebuilder controller namespace mixup, PR #4251
- BSL controller status update, Issue #2488

# Oct 5, 2021
### Attendees
- Jonas Rosland (VMware)
- Dave Smith-Uchida (VMware)
- Scott Seago (Red Hat)
- Bridget McErlean (VMware)
- Rafael Brito (VMware)
- Frankie Gold (VMware)

### Status Updates - items working towards roadmap
- [Velero 1.7.0](https://github.com/vmware-tanzu/velero/releases/tag/v1.7.0) has been released!
- Dave
    - Community support
    - Upload Progress monitoring/ItemSnapshotter - working on restore paths
    - @ Kubecon next week
- Bridget
    - Starting 1.8 work
        - Plugin versioning
        - Data Movement
    - Upcoming PTO

### Discussion Topics
- Jonas
    - KubeCon EU CFP starts Oct 25 - brainstorming time!
        - Dave - Velero + Sonobuoy, verifying conformance before and after restore
        - Dave - Astrolabe
- brito-rafa: other quick update on Pre/Post Backup/Restore plugins design (without the need screenshare this time :) - added more color how the plugins will be loaded/executed). [MR 4083](https://github.com/brito-rafa/velero/blob/newplugin-4067/design/new-prepost-backuprestore-plugin-hooks.md)

### Contributor Shoutouts
- [@danfengliu](https://github.com/danfengliu): [Fix plugins incompatible issue in upgrade test](https://github.com/vmware-tanzu/velero/pull/4141)
- [@dunglas](https://github.com/dunglas): [[velero] fix extraEnvVars support](https://github.com/vmware-tanzu/helm-charts/pull/310)
- [@dunglas](https://github.com/dunglas): [[velero] docs: fix helm 3 argument order](https://github.com/vmware-tanzu/helm-charts/pull/309)
- [@weseven](https://github.com/weseven): [[velero] Allow to define resource requests/limits for the containers in the upgrade/cleanup job](https://github.com/vmware-tanzu/helm-charts/pull/305)

# Sep 28, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Daniel Jiang (VMware)
- Bridget McErlean (VMware)
- Wenkai Yin(VMware)
- Scott Seago (Red Hat)
- Rafael Brito (VMware)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Jiaolin Yang (VMware)
- Phuong N. Hoang (Dell-EMC)

### Status Updates - items working towards roadmap
- Dave
    - ItemSnapshotter PR ready for review/merge
    - Velero + Sonobuoy cluster validation
- Daniel
    - Velero v1.7.0 rc2 is ready
    - Velero v1.7.0 and new version of AWS/GCP/Azure/CSI plugins will be GAed around 30th Sep
- Wenkai Yin
    - Velero v1.7.0 release
    - Start to do investigation for 1.8 items
- Bridget
    - Internal releases
    - Picking up plugin versioning again and other 1.8 items

### Discussion Topics
- brito-rafa: another round of conversation on Pre/Post Backup/Restore plugins (added graphic (text) displaying plugins execution and proposing additional status fields). [MR 4083](https://github.com/brito-rafa/velero/blob/newplugin-4067/design/new-prepost-backuprestore-plugin-hooks.md)
- Eleanor - a note about the 1.8 roadmap
- Eleanor Kubernetes data protection strategy

# Sep 21,2021
### Attendees
- Jonas Rosland (VMware)
- Scott Seago (Red Hat)
- Dave Smith-Uchida
- Bridget McErlan (VMware)
- Frankie Gold (VMware)
- Phuong N. Hoang (Dell-EMC)

### Status Updates - items working towards roadmap
- Dave
    - 1.7.0 release stuff
- Bridget
    - Still preparing for 1.7.0 release (testing, internal build process)
### Discussion Topics
- Eleanor - can I delete unused labels and generally review label usage?
- brito-rafa: another round of conversation on Pre/Post Backup/Restore plugins (added feedback from last call). https://github.com/vmware-tanzu/velero/pull/4083
- Scott: restic-restore helper doesn't run when pod has runAsNonRoot:true https://github.com/vmware-tanzu/velero/issues/2437

### Contributor shoutouts!
- [@danfengliu](https://github.com/danfengliu): [Recovery the workround for aws pending issue](https://github.com/vmware-tanzu/velero/pull/4160)

# Sep 14,2021
### Attendees
- Jonas Rosland (VMware)
- Frankie Gold (VMware)
- Dave Smith-Uchida (VMware)
- Bridget McErlean (VMware)
- Scott Seago (Red Hat)
- Phuong Hoang (Dell-EMC)
- Eleanor Millman (VMware)
- Wenkai Yin(VMware)
- Rafael Brito (VMware)
- Jiaolin Yang (VMware)
- Danfeng Liu (VMware)
- Daniel Jiang (VMware)

### Status Updates - items working towards roadmap
- [Velero 1.7.0 RC 1 now available](https://github.com/vmware-tanzu/velero/releases/tag/v1.7.0-rc.1)
- Dave - working on ItemSnapshotter, Upload Progress and 1.8 roadmap
- Bridget: 1.7 RC testing
- Wenkai Yin: 1.7 RC testing
- Daniel Jiang: 1.7 RC testing
### Discussion Topics
- Dave - ItemSnapshotter plugin.  Will merge post-1.7
- Jonas- Adopters and linked resources
- Rafael (@brito-rafa) - Pre/Post-Backup/Restore plugin hooks design document: [#4083](https://github.com/vmware-tanzu/velero/pull/4083)
- Eleanor - 1.8 possible items

### Contributor shoutouts!
- [@danfengliu](https://github.com/danfengliu): [Add upgrade test into E2E tests](https://github.com/vmware-tanzu/velero/pull/4058)
- [@codegold79](https://github.com/codegold79): [Validate namespace in velero backup create command](https://github.com/vmware-tanzu/velero/pull/4057)
- [@sseago](https://github.com/sseago): [Distinguish between different unnamed node ports when preserving](https://github.com/vmware-tanzu/velero/pull/4026)
- [@danfengliu](https://github.com/danfengliu): [Update the documents for the release 1.3.0](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/88)
- [@kahirokunn](https://github.com/kahirokunn): [fixes for CVE-2021-3121 and CVE-2021-3580](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/87)
- [@danfengliu](https://github.com/danfengliu): [Update the documents for the release 1.3.0](https://github.com/vmware-tanzu/velero-plugin-for-gcp/pull/67)

# Sep 7, 2021
### Attendees
- Bridget McErlean (VMware)
- Dave Smith-Uchida (VMware)
- Jonas Rosland (VMware)
- Scott Seago (Red Hat)
- Eleanor Millman (VMware)

### Status Updates - items working towards roadmap
 - Bridget:
     - Working towards 1.7 release
     - Fixed [#4053](https://github.com/vmware-tanzu/velero/issues/4053) - Skipping backup/restore of Downward API volumes with restic
     - Now investigating [#4080](https://github.com/vmware-tanzu/velero/issues/4080) (CRD backup/restore). May be a 1.7 release blocker
 - Dave
     - RC1 for 1.7
     - ItemSnapshotter plugin implementation finish-up
     - Community support
### Discussion Topics
- [@brito-rafa](https://github.com/brito-rafa) Design of four new plugin hooks, pre/post backup/restore MR WIP [#4083](https://github.com/vmware-tanzu/velero/pull/4083). Please note these plugins are fundamentally different from existent plugins, which are currently executed per resource item. These plugins are to be executed once per backup and restore (before and after).
- Phuong Hoang: adding annotation to Velero pod to direct network traffic
- Bridget: Investigating [#4080](https://github.com/vmware-tanzu/velero/issues/4080) where Velero is failing to back up CRDs that have gone through v1beta1->v1 upgrade, and cluster upgrade to 1.22. According the API server, they aren't valid (fail `NonStructuralSchema`). Is this expected for all v1beta1->v1 upgrades? Any opinions or guidance on Velero behaviour here?
- Dave: Discuss https://github.com/vmware-tanzu/velero/pull/3708 risks and alternative approaches

### Contributor shoutouts!

# Aug 24, 2021
### Attendees
- Daniel Jiang (VMware)
- Wenkai Yin (VMware)
- Scott Seago (Red Hat)
- Jonas Rosland (VMware)
- Bridget McErlean (VMware)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Jiaolin Yang (VMware)
- Rafael Brito (VMware)
- Phương Hoàng ̣(Dell-EMC)


### Status Updates - items working towards roadmap
- Daniel:
    - PR [#4022](https://github.com/vmware-tanzu/velero/pull/4022) resolved all comments and pending for another approval from Dave
- Wenkai Yin
    - E2E pipeline framework is done, working to improve the stability
    - Moving the base image to distroless
- Bridget
    - Working through PR review backlog
    - Pushed [Phuong's branch to vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/tree/plugin-interface-v2) to allow for shared collaboration
        - Will start contributing there
    
### Discussion topics
- [@brito-rafa](https://github.com/brito-rafa) Four new hooks proposed [#4067](https://github.com/vmware-tanzu/velero/issues/4067): PreBackup, PostBackup, PreRestore and PostRestore. Design proposal in WIP.
- [@reasonerjt](https://github.com/reasonerjt) (Daniel): How do we avoid triggering the operator code when the CR is restored? - [#4045](https://github.com/vmware-tanzu/velero/issues/4045) suggested we may allow user to customize the order for restoring the resources but there still may be other issues if user is using operator? 
    **Notes:**
    - When doing a cluster B/R.  We can allow users to customize the ordering, so the controllers are restored last.
    - When the controllers are running on the target cluster, we may leverage some hook mechanism to disable the operator before the restore starts
    - Some operators may try to handle the new resources when they start.  We may the existing annotation, make sure the resources are annotated when they are restored by velero and make it public, and let the operators decide  what to do. 

### Contributor shoutouts!
- [@jacklu1024](https://github.com/jacklu1024): [Fix log print error using a wrong var name](https://github.com/vmware-tanzu/velero/pull/4063)
- [@eleanor-millman](https://github.com/eleanor-millman): [new roadmap for 1.7](https://github.com/vmware-tanzu/velero/pull/4048)
- [@alrs](https://github.com/alrs): [internal/delete: fix dropped error](https://github.com/vmware-tanzu/velero/pull/4016)


# Aug 17, 2021
### Attendees
- Jonas Rosland (VMware)
- Bridget McErlean (VMware)
- Dave Smith-Uchida (VMware)
- Scott Seago (Red Hat)
- Phuong Hoang (Dell-EMC)

### Status Updates - items working towards roadmap
- Bridget:
    - [Velero v1.6.3](https://github.com/vmware-tanzu/velero/releases/tag/v1.6.3) has been released.
        - This release introduces compatibility with Kubernetes 1.22.
    - Catching up on PR reviews
    - Will make feature branch for plugin versioning work
- Dave
    - Upload progress monitoring
### Discussion topics
- State of upload progress monitoring demo (Dave)

### Contributor shoutouts!
- [@kaovilai](https://github.com/kaovilai): [Update ibm-config.md](https://github.com/vmware-tanzu/velero/pull/4024)
- [@alrs](https://github.com/alrs): [pkg/install: fix dropped error](https://github.com/vmware-tanzu/velero/pull/4002)
- [@mahaupt](https://github.com/mahaupt): [Restic Backup: Add check if Pod is successful or failed for emptyDir.…](https://github.com/vmware-tanzu/velero/pull/3993)

# Aug 10, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Wenkai Yin(VMware)
- Bridget McErlean (VMware)
- Daniel Jiang(VMware)
- Jiaolin Yang(VMware)
- Shawn Hurley(RedHat)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Phuong N. Hoang (Dell-EMC)

### Status Updates - items working towards roadmap
- Dave: Working on upload progress monitoring
- Bridget:
    - Still working towards v1.6.3
        - Stop using v1beta1 APIs for CRD readiness check [#4015](https://github.com/vmware-tanzu/velero/pull/4015)
        - Skip APIService restores for Kubernetes managed services[#4028](https://github.com/vmware-tanzu/velero/pull/4028)
- Wenkai:
    - Still  working on the regular  e2e test on AWS
- Daniel:
    - PR for `velero debug` is submitted: https://github.com/vmware-tanzu/velero/pull/4022
    - Start to verify velero on IPv6, I'll try setup IPv6 env via our test-infra, if it can't be done, I'll verify on KinD on IPv6

### Discussion topics
- Dave: Should we fold plugin timeouts into new ItemSnapshotter only?
- 
# July 27, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Daniel Jiang (VMware)
- Bridget McErlean (VMware)
- Scott Seago (sseago)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Jenting Hsiao (SUSE)

### Status Updates - items working towards roadmap
- Dave:
    - Working on 1.6.3 uninstall for CRDs
    - Working on ItemSnapshotter for upload progress monitoring
    - Community support this week
- Daniel
    - The Design of `velero debug` has been merged:
https://github.com/vmware-tanzu/velero/pull/3973 thanks for the review     
    
- Bridget
    - Released v1.2.1 of the AWS, Azure and GCP plugins (includes same security fixes as Velero 1.6.2)
    - Worked with Phuong on the plugin versioning
    - Will be working towards the v1.6.3 release this week
- WenkaiYin:
    - Only run the `Basic` e2e test cases for pull request [#3989](https://github.com/vmware-tanzu/velero/pull/3989)
    - Still working on the automation work of regular end-to-end test
        - Cases pass on vSphere with several patches, will submit pull requests
        - Start to investigate running test on AWS
### Discussion topics
- Dave: Adding a proposal requirement for large/substantial code changes.  Should outline what is being done and how it will change workflows
- Dave: We are adding progress for snapshots.  Does it make sense to have progress when creating items from snapshots/deleting snapshots?
- Phuong: quick update on plugin versioning
    - Design: https://github.com/vmware-tanzu/velero/pull/3855
    - First draft implementation: https://github.com/phuongatemc/velero/tree/enhance-plugin-interface-with-timeout
    - Testing?

### Shoutouts
- [@jaidevmane](https://github.com/jaidevmane): [Fixing multipleNamespaceTest bug - Missing expect statement in test](https://github.com/vmware-tanzu/velero/pull/3983)
- [@OGtrilliams](https://github.com/OGtrilliams): [Adding Replicated logo to adopters page - take 2](https://github.com/vmware-tanzu/velero/pull/3958)
- [@alrs](https://github.com/alrs): [pkg/restore: fix dropped error](https://github.com/vmware-tanzu/velero/pull/3955)

# July 20, 2021
### Attendees
- Bridget McErlean (VMware)
- Scott Seago (Red Hat)
- Jonas Rosland (VMware)
- Frankie Gold (VMware)
- Dylan Murray (Red Hat)

### Status Updates - items working towards roadmap
- Bridget:
    - Released [v1.6.2](https://github.com/vmware-tanzu/velero/releases/tag/v1.6.2) which includes security fixes
    - Need to update plugins to reference new version
    - Will be working with Phuong on plugin versioning
    - Need to review [#3614 (CRD upgrade to v1)](https://github.com/vmware-tanzu/velero/pull/3614)
- Daniel:
    - PR for `velero debug` design doc, please review: [#3793](https://github.com/vmware-tanzu/velero/pull/3973)
- Jonas:
    - New maintainers!!

### Discussion topics

### Shoutouts
- [@jaidevmane](https://github.com/jaidevmane): [Fix -install-velero flag for e2e tests](https://github.com/vmware-tanzu/velero/pull/3919)

# July 13, 2021
### Attendees
- Daniel Jiang (VMware)
- Jonas Rosland (VMware)
- Scott Seago (Red Hat)
- Bridget McErlean (VMware)
- Wenkai Yin(VMware)
- Dave Smith-Uchida (VMware)
- Jiaolin Yang (VMware)
- Phuong Hoang (Dell-EMC)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Danfeng Liu (VMware)
- Jenting Hsiao (SUSE)

### Status Updates - items working towards roadmap
- Daniel:
    - First round review of the design of "velero debug", prototyping.
- Bridget:
    - Catching up on community support
    - Preparing [1.6.2](https://github.com/vmware-tanzu/velero/milestone/37) release
        - Will include security fixes

- Wenkai Yin:
    - In progress: enhancement for the E2E test
- Dave:
    - Working on upload progress
    - Release planning

### Discussion topics
- Daniel:
    - Walk through the design of "velero debug": 
https://docs.google.com/document/d/1riGBkil0Xg34OpkhMLrP8gF1EsfWwJVMDsaFu865pw4/edit?usp=sharing
    - Demo 
- Phuong: 
    - Issue https://github.com/vmware-tanzu/velero/issues/3933 should be fixed in the Velero code instead of plugin.
- Eleanor:
    - v1 versus v1+v1beta1 support
        some thoughts in discussion:
        - 1.6.3 both v1b1, v1, test both v1b1 and v1
        - 1.7 support only v1
        - but new version must handle the backup of older versions.

- Jonas:
    - Maintainership and Governance

### Shoutouts
- [@reasonerjt](https://github.com/reasonerjt): [Enable stale bot](https://github.com/vmware-tanzu/velero/pull/3937)
- [@jenting](https://github.com/jenting): [Upgrade Velero ClusterRoleBinding to use v1 API](https://github.com/vmware-tanzu/velero/pull/3926)
- [@tareqhs](https://github.com/tareqhs): [[velero] allow disabling schedule in value overrides](https://github.com/vmware-tanzu/helm-charts/pull/283)
- [@jenting](https://github.com/jenting): [[velero] Quote string](https://github.com/vmware-tanzu/helm-charts/pull/276)

# July 6, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Dylan Murray (Red Hat)
- Scott Seago (Red Hat)
- Bridget McErlean (VMware)
- Eleanor Millman (VMware)
- Phuong Hoang (Dell-EMC)
### Status Updates - items working towards roadmap
- Bridget:
    - Catching up after PTO
    - Will be focusing on community support catch up this week
    - Will push changes for the plugin design doc
- dave
    - 1.7 Roadmap
    - Working on upload progress monitoring
    - Training for Beijing team
    - POC work
### Discussion topics
- Eleanor
    - Revised 1.7 roadmap
    - 30 day keep default time
- Phuong:
    - Plugin versioning implementation
    - Restore Pod failed because PriorityClass is not included in Backup even when --include-cluster-resource is set.
- Dylan
    - E2E testing follow-up (https://github.com/vmware-tanzu/velero/pull/3888)

### Shoutouts
- [@ywk253100](https://github.com/ywk253100): [Enable the E2E test on Github Action](https://github.com/vmware-tanzu/velero/pull/3912)
- [@caiofralmeida](https://github.com/caiofralmeida): [[velero] set useOwnerReferencesInBackup to schedule spec if it's set on values](https://github.com/vmware-tanzu/helm-charts/pull/277)
- Thank you, JenTing, for supporting the community so much, especially on the slack channels! (from Eleanor)

# June 29, 2021
### Attendees
- Dave Smith-Uchida (VMware)
- Dylan Murray (Red Hat)
- Jonas Rosland (VMware)
- Divya Rani (VMware)
- Shubham Pampattiwar (Red Hat)
- Scott Seago (Red Hat)
- Rafael Brito (VMware)

### Status Updates - items working towards roadmap
- dave
    - Working on upload progress monitoring
    - Training for Beijing team
    - POC work
    - Reviews (this week)
### Discussion topics
- Dylan
    - Velero E2E testing requirements
    - Ability to run E2E tests against an already installed Velero
        - Use --install-velero=false on the Ginkgo command line.  We could add this to the Makefile and an environment variable there
        - Preserving ability to use installed Velero is very important for RedHat E2E use cases

### Shoutouts

- [@jenting](https://github.com/jenting): [[velero] Bump version v1.6.1](https://github.com/vmware-tanzu/helm-charts/pull/278)


# June 22, 2021
### Attendees
- Jonas Rosland (VMware)
- Bridget McErlean (VMware)
- Phuong Hoang (Dell-EMC)
- Dave Smith-Uchida (VMware)
- Eleanor Millman (VMware)
- Dylan Murray (Red Hat)
- Frankie Gold (VMware)
- Abigail McCarthy (VMware)


### Status Updates - items working towards roadmap
- [jonas] Community meeting schedule update
- bridget:
    - Preparing 1.6.1 release. Branch is ready, now running tests prior to creating the tag.
- dave
    - Working on upload progress monitoring
    - Training for Beijing team
### Discussion topics
- Phuong: Restore application with operator: operator based on CR to deploy application pods.  When the operator pod and CR being restored, it may intefere with the restore workflow of Velero.   
- bridget: Upgrading Velero CRDs to use V1 APIs
     - Kubernetes 1.22 is fast approaching (probably prior to Velero 1.7)
### Contributor Shoutouts
- [@Patil2099](https://github.com/Patil2099): [Fix:rss link blindly appends /blog/index.html](https://github.com/vmware-tanzu/velero/pull/3886)
- [@reasonerjt](https://github.com/reasonerjt): [Fix the link of release information](https://github.com/vmware-tanzu/velero/pull/3883)
- [@alaypatel07](https://github.com/alaypatel07): [skip backuping projected volume when using restic](https://github.com/vmware-tanzu/velero/pull/3866)
- [@sseago](https://github.com/sseago): [regression introduced in 1.6 restore progress: fix CR restore](https://github.com/vmware-tanzu/velero/pull/3845)
- Abbie

# June 15, 2021
### Attendees
- Bridget McErlean (VMware)
- Jonas Rosland (VMware)
- Scott Seago (Red Hat)
- Dylan Murray (Red Hat)
- Frankie Gold (VMware)
- Eleanor Millman (VMware)
- Phuong Hoang (Dell-EMC)

### Status Updates - items working towards roadmap
- bridget:
    - Preparing for Velero 1.6.1
        - Will include a fix for backing up on Kubernetes 1.21 (Thanks, Alay Patel for helping to diagnose and fix!)
        - Also need to fix [#3870](https://github.com/vmware-tanzu/velero/issues/3870)
    - Onboarding new team members
    - Plugin versioning design doc ([PR 3855](https://github.com/vmware-tanzu/velero/pull/3855))
- jonas:
    - Community meeting time for Asia-Pacific time zones ([poll here](https://doodle.com/poll/u3yg9gyv8wgy5928))


### Discussion topics
- Dave:
    - Use of projects.registry.vmware.com instead of DockerHub for image distribution + code signing
    - Definition of a "toolkit" library for Velero?


### Contributor Shoutouts
- [@alaypatel07](https://github.com/alaypatel07): [skip backuping projected volume when using restic](https://github.com/vmware-tanzu/velero/pull/3866)
- [@a-mccarthy](https://github.com/a-mccarthy): [Update MinIO docs for correct AWS plugin version](https://github.com/vmware-tanzu/velero/pull/3814)
- [@a-mccarthy](https://github.com/a-mccarthy): [Update Enable API Group Versions Feature docs](https://github.com/vmware-tanzu/velero/pull/3809)
- [@snorwin](https://github.com/snorwin): [[velero] Fix scratch volume mount](https://github.com/vmware-tanzu/helm-charts/pull/271)
- [@mkilchhofer](https://github.com/mkilchhofer): [[velero] Add container level SecurityContext](https://github.com/vmware-tanzu/helm-charts/pull/221)

# June 8, 2021
### Attendees
- Jonas Rosland (VMware)
- Nolan Brubaker (VMware)
- Dave Smith-Uchida (VMware)
- Phuong Hoang (Dell-EMC)
- Scott Seago (Red Hat)
- Bridget McErlean (VMware)
- Carlisia Thompson (VMware)
- Eleanor Millman (VMware)
- Frankie Gold (VMware)
- Daniel Jiang (VMware)
- Wenkai Yin (VMware)
- Steven Ren (VMware)
- Jiaolin Yang (VMware)
- Rafael Brito (VMware)
- Dylan Murray (Red Hat)
- Abigail McCarthy (VMware)

### Status Updates - items working towards roadmap
- [jonas] Maintainer Team update
- dave - Reviews
- bridget
    - Reviews
    - Design doc for plugin versioning

### Discussion topics
- Phuong:
    - Scale test and related issues when backup and restore a namespace with a lot of resources
        - https://github.com/vmware-tanzu/velero/issues/3851
        - https://github.com/vmware-tanzu/velero/issues/3852
        - https://github.com/vmware-tanzu/velero/issues/3853
    - Namespace Replication: backup a namespace on original cluster and restore it directly on another cluster 

### Contributor Shoutouts

# June 1, 2021
### Attendees
- Jonas Rosland (VMware)
- Carlisia Thompson (VMware)
- Dave Smith-Uchida (VMware)
- Bridget McErlean (VMware)
- Phuong N. Hoang (Dell-EMC)
- Frankie Gold (VMware)
- Eleanor Millman (VMware)
- Scott Seago (Red Hat)
- Abigail McCarthy (VMware)
- Daniel Jiang (VMware)

### Status Updates - items working towards roadmap
- carlisia
    - Updating [Requirements for Carvel configuration by carlisia · Pull Request #3752 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3752)
- dave
    - PTO
    - This week - upload progress monitoring
- bridget
    - Had plugin versioning design meeting with Phuong and Scott
        - Incorporating comments and will create PR today

### Discussion topics
- Phuong: OpenShift pluins being executed "too frequently" which raise concerns on the total backup time in general.

### Contributor Shoutouts
None this week

# May 25, 2021
### Attendees
- Carlisia Thompson (VMware)
- Nolan Brubaker (VMware)
- Bridget McErlean (VMware)
- Alay Patel (Red Hat)
- Scott Seago (Red Hat)
- Frankie Gold (VMware)

### Status Updates - items working towards roadmap
- carlisia
    - Addressed code reviews and running final kind tests for [Consolidate api clients for e2e tests by carlisia · Pull Request #3764 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3764)
    - Next, review:
        - Plugin versioning design doc in progress: https://docs.google.com/document/d/11LMzw79D-bOANrUgvoHcaEzz1MT-Wh-3_C6ufp4r8sk/edit?usp=sharing
        - [PV rename/remapClaimRefNS were being skipped when there was no snapshot by sseago · Pull Request #3708 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3708)
        - Update [Requirements for Carvel configuration by carlisia · Pull Request #3752 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3752)
- nrb
    - Started a [draft of the velero debug command](https://docs.google.com/document/d/1uQjXiuwo0b7dUbV2W66QIMcDAeX722juk6qNx_d2Lt8/edit?usp=sharing) design doc.
    - Need to research how to identify linked objects in the manifest doc
    - Last week as a full-time Velero contributor
- bridget
    - Requesting feedback on [plugin versioning design doc](https://docs.google.com/document/d/11LMzw79D-bOANrUgvoHcaEzz1MT-Wh-3_C6ufp4r8sk/edit?usp=sharing)
    - Catching up on PR reviews
### Discussion topics
- carlisia
    - I have a (great!) announcement
        - Bridget got promoted to Senior Member of Technical Staff 🎉

### Contributor Shoutouts
- [@a-mccarthy](https://github.com/a-mccarthy): [Add information about compression in Velero](https://github.com/vmware-tanzu/velero/pull/3818)
- [@sseago](https://github.com/sseago): [Add PVC UID label to PVR (as we already have for PVB)](https://github.com/vmware-tanzu/velero/pull/3792)

# May 18, 2021
### Attendees
- Phuong Hoang (Dell-EMC)
- Bridget McErlean (VMware)
- Carlisia Thompson (VMware)
- Frankie Gold (VMware)
- Eleanor Millman (VMware, PM)
- Scott Seago (Red Hat)
- Chris Little (VMware)

### Status Updates - items working towards roadmap
- nrb
    - Absent due to doctor appointment
    - Have rough draft of proposal for velero debug
- bridget
    - Plugin versioning design doc in progress: https://docs.google.com/document/d/11LMzw79D-bOANrUgvoHcaEzz1MT-Wh-3_C6ufp4r8sk/edit?usp=sharing
        - Please leave comments/feedback (hopefully easier to do in Google docs vs PR)
        - Will present at next week's meeting
- carlisia
    - Refined requirements for Carvelizing velero (https://github.com/vmware-tanzu/velero/pull/3752)
    - Opened some PRs to have the same GH action that randomly requests reviews from only 2 maintainers
    - Need review on this: [Consolidate api clients for e2e tests by carlisia · Pull Request #3764 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3764)
    - Have PRs to review
- eleanor
    - Finished issue backlog triage. Of 411 issues:
        - 122 issues were closed (because they don't align with our direction and/or we don't think we'd get to them for at least two years)
        - 73 issues are being considered for our releases in 2022 (this number will be further reduced in a deeper dive in a few weeks)
        - ~140 issues are being considered for our 1.7 or 1.8 releases in 2021 (this number will be further reduced in a deeper dive in a few weeks)
        - ~70 issues are support tickets

### Discussion Topics
### Contributor Shoutouts

# May 11, 2021

### Attendees
 - Bridget McErlean, VMware
 - Scott Seago, Red Hat
 - Dave Smith-Uchida, VMware
 - Eleanor Millman, VMware (PM)
 - Nolan Brubaker, VMware
 - Pradeep Jigalur, VMware
 - Frankie Gold, VMware
 - Phuong Hoang, Dell-EMC
 - Naeil Ezzoueidi, AWS
 - Alay Patel, Red Hat
 - Chris Little, VMware
### Status Updates - items working towards roadmap
 - nrb
     - Announcement
     - Committing to working on [`velero debug`](https://github.com/vmware-tanzu/velero/issues/3760) and [manifest](https://github.com/vmware-tanzu/velero/pull/3466) design docs
    
 - bridget:
     - Catching up after PTO
     - Delayed getting the plugin versioning design doc out
 - dave
     - Working through issue backlog with Eleanor and Nolan
     - Added multiple NS backup/restore e2e test (PR)
     - Astrolabe demo work
     - PTO May 17-May 28
 - eleanor
     - Split up the #velero channel on the Kubernetes slack. #velero-users is for users to help each other, #velero-dev is for Velero development-related discussions. As always, go to Github Community Q+A for help from maintainers (see pinned post in either channel)
     - More details on the backlog grooming that Dave mentioned
     - Currently triaging issues into three catagories:
         - "current" - might be addressed in 1.7 or 1.8 (roughly, 2021)
         - "icebox" - might be addressed in 2.0 or later (roughly, 2022), will have label 'icebox'
         - closed
     - Started with 411 issues a week ago, triaged 134 issues (31 stayed as current, 42 iceboxed, 61 closed). 277 issues left to triage!
### Discussion Topics
  - bridget:
      -  Scott Seago has [joined the core maintainer team](https://github.com/vmware-tanzu/velero/pull/3747)! Welcome, Scott!
          - If you’d like to join us, take a look at our [Governance document](https://github.com/vmware-tanzu/velero/blob/main/GOVERNANCE.md)
  - @codegold79, @PradeepJigalur [Proposed blog post: Blog for Velero site Developer's Guide: to Velero (MacOS Version) Using Minio](https://github.com/vmware-tanzu/velero/pull/3777)
  - Alay: 
      - Issue we hit while running velero with custom s3 server, https://github.com/vmware-tanzu/velero/issues/3771
      - Subtle differences in how ListObjectsV2 and ListObject is implemented
  - nrb
      - Minio relicensed to AGPL, we may have to find an alternative

### Contributor Shoutouts
- [@uncycler](https://github.com/uncycler): [[velero] Allow better customization for upgrade-crds job](https://github.com/vmware-tanzu/helm-charts/pull/257)


# April 27, 2021

### Attendees
 - Jonas Rosland, VMware
 - Nolan Brubaker, VMware
 - Dave Smith-Uchida, VMware
 - Bridget McErlean, VMware
 - Carlisia Thompson, VMware
 - Eleanor Millman, VMware (PM)
 - Phuong Hoang, Dell-EMC
 - Scott Seago, Red Hat
 - JenTing Hsiao, SUSE

### Status Updates - items working towards roadmap
- dave
    - Team updates
    - Finishing off upload progress spec (https://github.com/vmware-tanzu/velero/pull/3416)
- nrb
    - Researching [Carvel](https://carvel.dev) suite documentation and recommendations in order to get started on bringing Velero into it.
    - Starting on a `velero debug` command that will leverage crashd scripts, need to get a rough design doc in
    - Carlisia and I will be joining Dylan Murray at [KubeCon EU, May 6 2021 (Next Thursday) at 3pm Brussels time](https://sched.co/iCE9) to discuss Konveyor and migration.

- bridget
    - Continuing on plugin versioning design work
- carlisia
    - [Hands-on Introduction to Velero | Rawkode Live - YouTube](https://www.youtube.com/watch?v=9Y9ApnAcExM) - David McKay
    - PR reviews
    - Researching Carvel

### Discussion Topics
- eleanor
    - What should we do with general discussion questions on the Velero slack channel? Also, how is it going with moving the support questions to Github?
    - Any recommendations on how we can track OSS community health? Contributers, PRs come to mind but wanted to know if anyone else had already been tracking community health (may be a question best for Jonas :) )

### Contributor Shoutouts
- [@arsulegai](https://github.com/arsulegai): [Fix typo in the restic document](https://github.com/vmware-tanzu/velero/pull/3728)
- [@josemaia](https://github.com/josemaia): [Fix typo in restic documentation](https://github.com/vmware-tanzu/velero/pull/3722)
- [@cpanato](https://github.com/cpanato): [[velero] Step down cpanato](https://github.com/vmware-tanzu/helm-charts/pull/255)
- [@jenting](https://github.com/jenting): [[velero] Remove helm2 from issue template](https://github.com/vmware-tanzu/helm-charts/pull/252)
- [@jenting](https://github.com/jenting): [[velero] Fix `helm upgrade` does not upgrade the CRDs](https://github.com/vmware-tanzu/helm-charts/pull/246)
- [@jenting](https://github.com/jenting): [Only publish the container image from the root repo](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/73)

### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)

[taisyo7333 (Daisuke Inoue)](https://github.com/taisyo7333)
[VolkerKozlowski](https://github.com/VolkerKozlowski)

We do have [unanswered questions](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a?discussions_q=category%3A%22Community+support+Q%26A%22+is%3Aunanswered).

# April 20, 2021

### Attendees
- Carlisia Thompson - VMware
- Eleanor Millman, VMware (PM)
- Jonas Rosland, VMware
- Bridget McErlean, VMware
- Scott Seago, Red Hat
- Dave Smith-Uchida, VMware
### Status Updates - items working towards roadmap

- carlisia
    - We now have a set of Velero logos available: [velero/assets at main · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/tree/main/assets)
    - Also: planning for v1.7
    - Learning Carvel (ytt + kapp)
    
|        |   Status  |
| ---- |  :------ |
| [Add logo assets by carlisia · Pull Request #3700 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3700) | My PR merged 🆗  |
| [Add Abbie to PR review requests by carlisia · Pull Request #3666 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3666) | My PR merged 🆗  |
| [Improve plugin release instructions by carlisia · Pull Request #3591 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3591) | PR open for review 📬  |
| [GH Action for adding issues to the milestone board is broken · Issue #3706 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/issues/3706) |  Bug 🐞 |


- bridget
    - Started design work for plugin versioning
- nrb
    - Returning from break
    - Picking up some design work from before (will bring it up in the discussion topics)
- dave
    - Product/roadmap definition
- ashish
    - CSI work scoping for 1.7

### Discussion Topics
 - Rahul Rathi
   - Delete backup requests getting stuck - https://github.com/vmware-tanzu/velero/issues/3701
- nrb
    - [Velero object manifest proposal](https://github.com/vmware-tanzu/velero/pull/3466)
    	- Shawn Hurley raises the issue that owner references may expect to be restored by the controller, *not* Velero. This is a challenge, for things like StatefulSets which must have their objects recreated bottom-up, while ClusterAPI needs to be created top down.

- Ayush Agrawal
    - Same location restore of a namespace with few PVs is going in indefinite loop.
      Issue observed on vSphere plugin version 1.1.0. It was working fine with version 1.0.2
      
- Eleanor
    - Roll call for future community meetings so we know who is on the call and what their affiliation is (if any)

### Contributor Shoutouts
- [@tobiasgiese](https://github.com/tobiasgiese): [[velero] deployment.yaml: add --disable-controllers argument](https://github.com/vmware-tanzu/helm-charts/pull/244)



# April 13, 2021
- carlisia
    - PTO most of last week

|  Description | Status |
|  ----------- | :------ |
| [AWS tests for the RC2 · Issue #3623 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/issues/3623) | ✅ |
    
- bridget
    - Velero 1.6 has been released!
    - https://github.com/vmware-tanzu/velero/releases/tag/v1.6.0
- dave
    - Testing & release physics
    - PR merging can resume 

- ashish
    - Mostly rc2 testing
### Discussion Topics
  - Tunde had a question regarding restores to cloud providers, giving this error:
      -  `error executing PVAction for persistent volumes
Caused by POST https://ec2.region.gov    x509 certificate signed by unknown authority`
     - Issue opened: https://github.com/vmware-tanzu/velero/discussions/3677

### Contributor Shoutouts PRs
- None today.

### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)
None this week. We do have [unanswered questions](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a?discussions_q=category%3A%22Community+support+Q%26A%22+is%3Aunanswered).


# April 6, 2021
- carlisia
    Theme for this week: more testing for the RC2 release.

| Description | Status |
| :----------- | :------ |
| [test install script](https://gist.github.com/carlisia/8b76bc24b78efbcd8932c60062babba1) | Wrote a tiny script for running multiple consecutive tests to install/uninstall Velero (wrt my AWS install/e2e failure) | ✅ |
| [Revert printer columns by carlisia · Pull Request #3652 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3652) | My PR merged 🆗 |
| [Update docs for v1.6.0 RC2 by carlisia · Pull Request #3660 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/pull/3660) |  My PR merged 🆗 |
| [Velero v1.6.0-RC2 is out, please test! · Discussion #3663 · vmware-tanzu/velero](https://github.com/vmware-tanzu/velero/discussions/3663) | Pre-release |

- bridget
    - Released [v1.5.4](https://github.com/vmware-tanzu/velero/releases/tag/v1.5.4)
        - Includes bug fixes and build script changes
- ashish
    - Mostly release testing last week and 
    - Tracking down to revert printer column change. [Issue 3656](https://github.com/vmware-tanzu/velero/issues/3656) This still needs investigation as to why 
- dave
    - Testing
    - Velero vision and strategy planning
### Discussion Topics
- What was the outcome/progress from last week’s discussion topics?
    - Last week...

- Eleanor
    - Have we considered directing help requests to Stack Overflow, rather than answering on the Velero slack? The Spring team does this and has found it helpful. Maybe this would inspire more Velero community members to help out those asking questions.


### Contributor Shoutouts PRs
- None today.

### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)
None this week. We do have [unanswered questions](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a?discussions_q=category%3A%22Community+support+Q%26A%22+is%3Aunanswered).


# March 30, 2021

### Status Updates - items working towards roadmap
- carlisia
    - Theme: more unblocking of items for the v1.6 release.
    - On community support

|        |  Description |  Status  |
| :----: | ----------- | :------ |
| [#3618](https://github.com/vmware-tanzu/velero/pull/3618) | [velero] Make uninstall more robust and informative (release blocker) | My PR merged 🆗| |
| [#3600](https://github.com/vmware-tanzu/velero/issues/3600) | [velero] [bug maybe] (Intermittently) Cannot install or run e2e tests on AWS due to deletebackuprequests failing to create and causing a server time out | Bug 🐞 |
| [#3629](https://github.com/vmware-tanzu/velero/pull/3629) | [velero] Runs vSphere tests with snapshots | Reviewed PR ✅  |
| [#3634](https://github.com/vmware-tanzu/velero/pull/3634) | [velero] Allow Dockerfiles to be configurable | Reviewed PR ✅  |

- dave
    - E2E tests with volume snapshots running/passing on vSphere, AWS & Azure
    - Release management

- bridget
    - RC is available: https://github.com/vmware-tanzu/velero/releases/tag/v1.6.0-rc.1

- nrb
    - Catching up after illness
    - Konveyor BOF: Thursday, May 6: 15:00 - 15:45 CEST
- ashish
    - Running tests on the v1.6 RC
- eleanor
    - Quick product update

### Discussion Topics
- What was the outcome/progress from last week’s discussion topics?
    - Last week...
- Frankie & Rafael: Would it be feasible for us to to import backup and restore packages as libraries and use these remotely from a cluster to backup and restore on other clusters? One reason to do this is to increase efficiency as Velero would only need to be installed on a service cluster and not every cluster. Another is security, where customers do not want to install Velero, which have pods with priviledged access, onto their production clusters.
    - https://github.com/vmware-tanzu/velero/issues/131
- carlisia
    - Is it useful to have a relase checklist? https://github.com/vmware-tanzu/velero/issues/3623

### Contributor Shoutouts PRs
- None today.

### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)
None this week. We do have [unanswered questions](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a?discussions_q=category%3A%22Community+support+Q%26A%22+is%3Aunanswered).

# March 23, 2021
### Status Updates - items working towards roadmap
- ashish
    - Working with Eleanor, our new PM to familiarize with 1.7 Roadmap.
- bridget
    - Created a document to describe test cases for releases ([PR 3601](https://github.com/vmware-tanzu/velero/pull/3601))
- carlisia
    |        | Description | Status  |
    | :----: | ----------- | :------ |
    |  | Tests for v1.6 release (release-blocker) | ✅ |
    | [#3605](https://github.com/vmware-tanzu/velero/pull/3605) | [velero] Fix uninstall + remove left over resources after test failure (release-blocker) | PR open for review 📬 |

    Next: 
    - have built the v1.2.0 images for plugins but still need to create releases (pending tests)
    - review Bridget's PR
- dave
    - Working thru getting 1.6 volume snapshots tests working on vSphere

# March 16, 2021

### Status Updates - items working towards roadmap
- carlisia
    - Theme: unblocking items for the v1.6 release.

|        | Description | Status  |
| :----: | ----------- | :------ |
| [#3489](https://github.com/vmware-tanzu/velero/pull/3489) | [velero] Use Credential from BSL for restic commands (release-blocker) | reviewed PR ✅ |
| [#3559](https://github.com/vmware-tanzu/velero/pull/3559) | [velero] Add E2E test for multiple credentials (release-blocker) | reviewed PR ✅ |
| [#3527](https://github.com/vmware-tanzu/velero/pull/3527) | [velero] Prefer conditional waiting over magic sleep (release-blocker) | reviewed PR ✅ |
| [#3583](https://github.com/vmware-tanzu/velero/pull/3583) | [velero] Restore progress reporting bug fix (release-blocker) | reviewed PR ✅ |
| [#3568](https://github.com/vmware-tanzu/velero/pull/3568) | [velero] Update upgrade docs (release-blocker) | PR merged 🆗 |
| [#3584](https://github.com/vmware-tanzu/velero/pull/3584) | [velero] Improve GH Action PR assign + labeling | PR open for review 📬 |
| [#3591](https://github.com/vmware-tanzu/velero/pull/3591) | [velero] Improve plugin release instructions | PR open for review 📬 |
| [AWS](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/75) / [GCP](https://github.com/vmware-tanzu/velero-plugin-for-gcp/pull/57) / [Azure](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/94) | [plugins] Update changelogs | PRs merged 🆗 |
| Issue [3493](https://github.com/vmware-tanzu/velero/issues/3493) | Initial scoping out of work for packaging with Carvel | Meeting ☎️ |
    -Next: 
        - push tags and run tests against v1.2.0 of the 3 Velero maintainted plugins
        - plan the rest of the week and start planning/organizing for v1.7
        - PR reviews

- bridget
    - Focusing on 1.6 release blockers
    - Multiple credentials work is complete
- dave
    - E2E tests with volume snapshots
    - Release candidate when E2E tests running/passing on AWS & vSphere
    - RC tests with latest/earliest K8S supported, Azure, AWS, Kind, vSphere, GCP
    - Manual tests pass
### Discussion topics
- carlisia
    - Welcome Eleanor, who officially starts this week! (PM for Velero)
    - e2e tests for Velero upgrades?

### Contributor Shoutouts PRs
- [@codegold79](https://github.com/codegold79): [Restore progress reporting bug fix](https://github.com/vmware-tanzu/velero/pull/3583)


### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)
None this week. We do have [unanswered questions](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a?discussions_q=category%3A%22Community+support+Q%26A%22+is%3Aunanswered).


# March 9, 2021

### Status Updates - items working towards roadmap
- nrb
    - Not a lot of progress on code items, mostly working on process stuff and internal builds.
- bridget
    - BSL and Plugin PRs merged for multiple credentials
    - Restic PR now ready for review: [PR 3489](https://github.com/vmware-tanzu/velero/pull/3489)
    - Working on E2E test for multiple credentials
- carlisia
    - Last week: community support + PR reviews of release blockers
    - This week: PR reviews + review of upload progress design + resolving support issue from last week (restore gets stuck restoring an nfs-pv using restic - (https://github.com/vmware-tanzu/velero/issues/3450)
- dave
    - vSphere stuff
    - Updated ROADMAP.md with 1.7.0 items (https://github.com/vmware-tanzu/velero/blob/main/ROADMAP.md)
    - This week - community support
- ashish
    - E2E tests flakyness:
        - Issue https://github.com/vmware-tanzu/velero/issues/3532
        - PR https://github.com/vmware-tanzu/velero/pull/3527
    - Restic upgrade:
        - https://github.com/vmware-tanzu/velero/pull/3528
### Discussion topics
- Eleanor Millman will be our new PM starting March 15, 2021
- Nolan: Go over [release-blockers for v1.6.0](https://github.com/vmware-tanzu/velero/projects/4?card_filter_query=label%3Arelease-blocker)
- Nolan: [Velero Roadmap update for v1.7.0](https://github.com/vmware-tanzu/velero/blob/main/ROADMAP.md#170-roadmap)
    - We will be moving to date-based releases, probably close to Kubernetes release dates.
    - This would be a 4 month cadence, and give us more realistic timeframes; what do folks think about this?
    - No matter what timeframe we pick, we'll be shipping what's included at that time and only stopping for critical bugs.
    - Leave comments on https://github.com/vmware-tanzu/velero/pull/3551
- Nolan: Working on a Velero vision for the future. Please leave a comment [on this hackmd](https://hackmd.io/a2nV4KtbS26FjOK7aVyXIw) if you'd like to share your thoughts.
### Contributor Shoutouts PRs
- [@jenting](https://github.com/jenting): [Add jenting as reviewer](https://github.com/vmware-tanzu/velero-plugin-for-gcp/pull/53)
- [@jenting](https://github.com/jenting): [Add jenting as reviewer](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/91)
- [@jenting](https://github.com/jenting): [[velero] Helm v2 deprecated](https://github.com/vmware-tanzu/helm-charts/pull/226)
- [@jenting](https://github.com/jenting): [[velero] Update chart maintainer](https://github.com/vmware-tanzu/helm-charts/pull/225)

### Contributor Shoutouts [Velero Q&A](https://github.com/vmware-tanzu/velero/discussions?discussions_q=is%3Aanswered)

![](https://i.imgur.com/6r4hwS3.png)




# March 2, 2021

### Status Updates - items working towards roadmap
- bridget
    - Multiple credentials support
        - Adding docs and E2E test
        - Need one more approval on [PR 3442](https://github.com/vmware-tanzu/velero/pull/3442), this will unblock [PR 3489](https://github.com/vmware-tanzu/velero/pull/3489)

- nrb
    - Not a lot of progress on roadmap last week, dealing with internal TKG builds
- ashish
    - Working on making e2e tests as part of our release pipeline.
- dave
    - Discussion on upload progress monitoring
    - Working on reviewing outstanding feature backlog
### Discussion Topics
- What was the outcome/progress from last week’s discussion topics?
    - Findings for what happens when a resource is in multiple API groups when processed by a custom plugin - new documentation merged in [#3498](https://github.com/vmware-tanzu/velero/pull/3498)

- v1.7.0 rough roadmap
    - Velero debug support, based on [crashd](https://github.com/vmware-tanzu/crash-diagnostics)
    - Trying to get CSI snapshot support to GA
    - Plugin versioning
    - Snapshot upload progress
    - Manifest data structure
    - Distroless container base image to reduce attack surface
    - Velero [Carvel](https://github.com/vmware-tanzu/carvel) installation
    - More detailed test plan; get more thorough in what we're actually looking for out of tests

### Contributor Shoutouts (PRs and Discussions)
- [@codegold79](https://github.com/codegold79): [Update in-code documentation to show resources can be specified with group name](https://github.com/vmware-tanzu/velero/pull/3498)
- [@slavina-rumenova](https://github.com/slavina-rumenova): [Adding check if disk description is empty](https://github.com/vmware-tanzu/velero-plugin-for-gcp/pull/46)
- [@justbert](https://github.com/justbert): [Add documentation around minimum required permissions](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/85)
- [@tareqhs](https://github.com/tareqhs): [[velero] customize client-qps and client-burst](https://github.com/vmware-tanzu/helm-charts/pull/222)
- [@peterekhator](https://github.com/peterekhator): [[velero] feat: add nodeselector for restic](https://github.com/vmware-tanzu/helm-charts/pull/218)
- [@cyril-corbon](https://github.com/cyril-corbon): [[velero] feat: add annotations for velero deployment and restic daemonset](https://github.com/vmware-tanzu/helm-charts/pull/217)
- [@codegold79](https://github.com/codegold79): [[Velero] Add velero component label and update docs](https://github.com/vmware-tanzu/helm-charts/pull/215)

# Feb 23, 2021

### Status Updates - items working towards roadmap
 - bridget
     - Multiple credentials support
         - BSL support in [PR 3442](https://github.com/vmware-tanzu/velero/pull/3442)
         - Restic support in draft [PR 3489](https://github.com/vmware-tanzu/velero/pull/3489)
         - Plugin support for [AWS](https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/69), [Azure](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/90), [GCP](https://github.com/vmware-tanzu/velero-plugin-for-gcp/pull/52)
         - Currently running tests and need to write docs
     - Added fix for restic restores when using namespace mapping: [PR 3475](https://github.com/vmware-tanzu/velero/pull/3475)
     - Released [Azure plugin v1.1.2](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/releases/tag/v1.1.2)
- carlisia
     - Addressed code reviews for the DownloadRequest controller - https://github.com/vmware-tanzu/velero/pull/3004
     - Looking at an issue with a capi cluster
     - PR reviews
- nrb
    - Reviewing [blockers for v1.6.0](https://github.com/vmware-tanzu/velero/pulls?q=is%3Apr+is%3Aopen+label%3Arelease-blocker)
    - Continuing to refine roadmap out to v1.9+
    - Testing an update to restic v0.12.0
- dave
    - Working on road map
    - Open review/discussion for Upload Progress monitoring design doc
        -  https://github.com/vmware-tanzu/velero/pull/3416
        -  Zoom - Feb 25, 2021 9:00 AM Pacific - https://VMware.zoom.us/j/94331975442?pwd=V2Rmci9kMjlOMWlHQUZqSkZKQ0ttdz09&from=addon
-  ashish
    -  Finishing up plumbing work for Velero e2e tests on internal platform.

### Discussion Topics
 - Any rotating topics we want to add here?
 - What was the outcome/progress from last week's discussion topics?
 - nrb: Started a design proposal for [a backup manifest data structure](https://github.com/vmware-tanzu/velero/pull/3466)
 - @codegold79 / @brito-rafa: Findings for what happens when a resource is in multiple API groups when processed by a custom plugin. Related issue: https://github.com/vmware-tanzu/velero/issues/3491
     - Plugin authors should specify fully qualified names in the ResourceSelector type
     - Action: Document ResourceSelector type
     - Action: Resources that have multiple views with shared UUIDs - define how to handle these properly on restore
         - Example: Deployments which move versions from v1.15 -> v1.16
         - Example: customresourcedefinitions.apiextensions.k8s.io v1beta1 -> v1 introduced different fields, but the object was the same one
 - dave: Using an outbound proxy - Any experience from the group on best practices?

### Contributor Shoutouts
- [@MadhavJivrajani](https://github.com/MadhavJivrajani): [added documentation for how velero handles encryption](https://github.com/vmware-tanzu/velero/pull/3463)
- [@aslafy-z](https://github.com/aslafy-z): [fix typo in item_hook_handler](https://github.com/vmware-tanzu/velero/pull/3361)
- [@aristosvo](https://github.com/aristosvo): [Security configuration Azure Storage Account with AKS](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/88)


# Feb 16, 2021

### Status Updates - items working towards roadmap
 - carlisia
     - Addressing code reviews for the DownloadRequest controller
     - PR reviews
 - bridget
     - Community support last week
     - Multiple credentials support
         - Draft PR for [BSL support](https://github.com/vmware-tanzu/velero/pull/3442)
         - Working on Restic support
         - Will continue on plugin support
     - Would like to release the Azure plugin this week
         - To release [PR 87](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/87)

- dave
    - Finishing up multi-cloud E2E tests PR
    - Worked with Nolan on roadmap
- nrb
    - Finished up some github actions

### Community Shoutout
- [@codegold79](https://github.com/codegold79): [Use label to select Velero deployment in plugin cmd](https://github.com/vmware-tanzu/velero/pull/3447)


# Feb 9, 2021

### Status Updates - items working towards roadmap
 - nrb
     - Helping implement credential support on volume snapshot locations
     - [Opened a PR to close issues if they're stale.](https://github.com/vmware-tanzu/velero/pull/3427) (PRs will not be closed as stale)
     - [Opened a PR for labeling issues and adding a PR template](https://github.com/vmware-tanzu/velero/pull/3431)
     - Working with Dave to solidify a roadmap for the next few versions
     - Reviews of [items defined as release blockers](https://github.com/vmware-tanzu/velero/pulls?q=is%3Apr+is%3Aopen+label%3Arelease-blocker).
         - This list is incomplete, but these are the PRs we're prioritizing
     - Aim to get a pre-release of v1.6.0 out by end of February
     - Playing with ["crashd"](https://github.com/vmware-tanzu/crash-diagnostics) to get info about a Velero install within a cluster.
         - Getting some sort of bundling would be helpful so we can put the Velero crashd scripts in our repo.
         - Would be part of a solution to [`velero debug`](https://github.com/vmware-tanzu/velero/issues/675) or something similar

- bridget
    - Working on multiple credential support
        - Blocked on [#3190](https://github.com/vmware-tanzu/velero/pull/3190) and [#3409](https://github.com/vmware-tanzu/velero/pull/3409) (working off these branches locally)
        - Will push branches for support in BSLs and VSLs once the above are merged
        - Work on restic support is still ongoing
- carlisia
    - Updated DownloadRequest PR, ready for review
    - Wrapping up addressing reviews for the BSL credentials field PR
    - Next: review PRs related to the multiple credentials change
    - After: PR review of the e2e tests
- dave
    - Community support last week
    - Upload progress design doc - https://github.com/vmware-tanzu/velero/pull/3416
    - Will schedule community design review on upload progress
    - E2E tests running automatically


### Discussion Topics
  - shawn-hurley (Shawn Hurley)/dave (Dave Smith-Uchida) - Have the Velero CLI use the active namespace in the current context (https://github.com/vmware-tanzu/velero/issues/3194)
      - This has links to multitenancy design - if Velero watches for backups & restores in different namespaces, this becomes important
      - Nolan owes architecture diagrams
  - Rahul Rathi - Ways to capture the volume size corresponding to every snapshot contained in a backup
      - Currently there is no place where Velero captures the snapshot sizes
      - Can the velero VolumeSnapshotter API add a way to report the size of the snapshot and the size of the volume?
      - Dave - snapshots could have dependencies
          - This is why there's a request for the original volume size
      - Nolan
          - Does the CSI API expose this?
              - There's a restoreSize field there
              - We'd need to add another field on the CSI objects, which is viable
          - How would this work with restic
              - Could use PV's size to start with
      - Also helps on restore
      - Dave - Can we get use cases?
          - May need a dry run
          - Give users an idea of how much data is going to be restored?
          - This would be hard to use across clouds
      - Requirements in priority
          - Volume size (in Velero and CSI API)
              - The VolumeSnapshotters are eventually going to be deprecated, so we'll need to make sure it gets into CSI
          - CSI and vSphere snapshots are a different path - they're BackupItemActions
              - We have the PV YAML in the backup, and can scrape it
          - Can we get a design doc?
  - Frankie (codegold79)/Rafael (brito-rafa) - Update on PR #3133 (Enable API Groups Feature)
    
### Contributor Shoutouts
- [@a-mccarthy](https://github.com/a-mccarthy): [remove FAQ pages](https://github.com/vmware-tanzu/velero/pull/3408)
- [@mike1808](https://github.com/mike1808): [Add colors to describe command](https://github.com/vmware-tanzu/velero/pull/3275)
- [@shellwedance](https://github.com/shellwedance): [Modify InitContainer checking function that potentially incurs error](https://github.com/vmware-tanzu/velero/pull/3198)
- [@aslafy-z](https://github.com/aslafy-z): [[velero] feat: allow servicemonitor to be deployed in another namespace](https://github.com/vmware-tanzu/helm-charts/pull/213)

# Feb 2, 2021

### Status Updates - items working towards roadmap
- carlisia:
    - Addressing code review for:
        - https://github.com/vmware-tanzu/velero/pull/3004
        - https://github.com/vmware-tanzu/velero/pull/3190
    - PR reviews

- bridget:
    - Focusing on PR reviews
    - Continuing on multiple credentials support
        - Will open more PRs once dependent PRs are reviewed/merged
- dave
    - Community support
    - Upload progress tracking design
- jonas
    - New website layout: https://github.com/vmware-tanzu/velero/pull/3279

### Discussion Topics
- pranavgaikwad (Pranav Gaikwad)
    - Need help building Velero CLI
 
### Community Shoutouts
None this week (lots of PRs pending reviews)

# Jan 26, 2021

### Status Updates - items working towards roadmap
- nrb:
    - Reviewing Frankie's PR for version negotiation at restore.
    - Reviewing PRs that multi-creds work depends on.
    - Tech debt items for v1.6.0 will be trimmed from the board this week and moved to v1.7.0
- bridget:
    - Continuing work on multiple credentials support
    - Reviewing PRs
- dave
    - e2e tests across multi-cloud
    - e2e test for multiple namespaces
### Discussion Topics
- Ritesh Patel from Nirmata will demo [Kyverno](https://kyverno.io/)
    - Please reach out to me for any questions at: ritesh@nirmata.com

- Pranav Gaikwad (@pranavgaikwad) Restore Progress feedback. Should the excluded resources be included in the count of items restored? Not included as per design. 

- Have a question? You can ask in [the Discussion Q&A](https://github.com/vmware-tanzu/velero/discussions/categories/community-support-q-a)

### Community Shoutouts
- [@MadhavJivrajani](https://github.com/MadhavJivrajani): [Raise logging level for PV deletion timeout](https://github.com/vmware-tanzu/velero/pull/3316)
- [@a-mccarthy](https://github.com/a-mccarthy): [Update docs to clarify backup location and relationship with other data](https://github.com/vmware-tanzu/velero/pull/3309)
- [@cpanato](https://github.com/cpanato): [[velero] Helm2 fix](https://github.com/vmware-tanzu/helm-charts/pull/205)
- [@cpanato](https://github.com/cpanato): [add stable repo to the new location](https://github.com/vmware-tanzu/helm-charts/pull/202)



# Jan 19, 2021 
### Status Updates
- carlisia
    - Almost done with addressing reviews for Download Request (https://github.com/vmware-tanzu/velero/pull/3004)

- bridget
    - Released v1.5.3
    - Helped out with some internal build processes
    - Working on POC for [multiple credentials](https://github.com/vmware-tanzu/velero/commit/8e967225319753f59f2e19c6cfa7da9fa1375cf8)
    - Need to review outstanding PRs
    
- nrb
    - Internal build updates for Velero v1.5.x series (build changes taking a while)
    - Reviewed timeout design w/ Phuong
        - My notes: https://hackmd.io/rGQuMa3XRDm7BW-CVVLAsg
- dave 
    - E2E tests running in AWS, Azure clouds
    - Working on next tests, CI/CD integration

### Discussion Topics
- carlisia
    - We are using GH Discussions for community support now (and other topics): https://github.com/vmware-tanzu/velero/discussions
- bridget
    - Multiple credentials POC demo
        - Velero PR: https://github.com/vmware-tanzu/velero/pull/3299
        - AWS plugin PR: https://github.com/vmware-tanzu/velero-plugin-for-aws/pull/69
- phuong: quick update on the plugin timeout design
    - Step 1. Add golang contexts into the plugin interfaces
        - Uses new `WithContext` variations to each fuction for backwards compatibility
    - Step 2. Determine timeouts & cancellation behavior
    - Plugin versioning: https://github.com/vmware-tanzu/velero/issues/3285
        - Helps with modifying plugin interfaces without requiring everyone upgrading in lock step
    - High level: looking for a pod-level timeout that covers ALL PVs connected.
    - Nolan's notes: https://hackmd.io/rGQuMa3XRDm7BW-CVVLAsg
    - Recording of the meeting: https://Dell.zoom.us/rec/share/EtlVa0vDa_fM0pzxArc9Izbq1LJwNpc1v5bfWcIwjCGzC4KDkjBqkudCWAGZqqI.e01a98H7-RO0y2_q Passcode: xH.vY3D5 
- Nolan & Dave will be doing a presentation on Velero at the Data Protection Working Group on Wednesday 1/26, 9am Pacific time
    - #wg-data-protection on the kubernetes slack
### Community Shoutouts

# Jan 12, 2021
### Status Updates
-    dave
    -    e2e tests running in Azure
    -    Working on e2e tests running against all clouds as install target
- nrb
    - Out most of last week due to family emergency
    - Reviewed https://github.com/vmware-tanzu/velero/issues/3191 for the cause of throttling log messages
        - Increase --client-burst & --client-qps if you see this. We'll get this increased in v1.6
    - Opened an issue for some of Velero's upcoming rearchitecture, https://github.com/vmware-tanzu/velero/issues/3229
    - Covering community support w/ Carlisia this week
- bridget
    - Community support last week
    - Working on [multiple credentials support](https://github.com/vmware-tanzu/velero/pull/2403)
        - Need to make a decision on approach to take
    - Need to follow up on some PRs that have been updated
-    carlisia
    -    This week will be PR reviews and addressing code reviews on my PRs
    -    Sharing community support with Nolan
    -    PTO this Thu and Fri

### Discussion Topics
- dave
    - Azure issues with memory limit and plug-in failure.  Hard to debug some plug-in failures.
        - nrb - There is an issue w/ Azure plugin where object storage chunk uploading uses the maximum memory of the Velero pod.
        - nrb - Adding ~10 log messages into the Backup CR seems useful, especially when it can't upload to object store
- Dylan
    - Ability to selectively patch resources on per restore basis. 
        - Use case is Secrets & CRs
            - User wants to continually patch Secrets vs replace it
            - Operators watching CRs, they wanted to make sure the operators were going to keep working
        - Current design of plugins is very much all or nothing.
            - Plugins should be able to allow mutations or patching
        - Give post hooks the backup manifest to help
        - When patching, this is a merge operation. That may result in a merged, incorrect object at the end
        - Can we add a way to download individual JSON from a backup to then re-submit with Kubectl?
            - This exists with the `velero backup download` command, but you need to take it out of a tarball
        - Can we modify the restoreitemaction plugin API to return an action?
            - The plugin could identify the relevant fields and return a patch object & the patch action
        - Action - Alay and Dylan to work on design doc
- Phuong: (phuong.n.hoang@dell.com) invite to design meeting for Velero plugin timeout 9am PST Friday Jan 15th. This is the Zoom meeting: https://Dell.zoom.us/j/91078486282?pwd=Yk9sU1UwT0NScXE2Q2oyRGV3K002QT09 
    - This is for timing out plugins generically
    - Enhance the plugins to use the Context for timeouts
    - Please add to https://groups.google.com/g/projectvelero
- carlisia
    - hit a temporary snag with using GH Discussion: https://github.com/github/feedback/discussions/3105
    - is HackMD getting slow again? Time to archive?
- nrb
    - Current v1.6.0 status: https://github.com/vmware-tanzu/velero/projects/4
        - Testing is moving along
        - Need to get multiple credential support design approved
- bridget
    - Can we do a v1.5.3 release in the meantime before 1.6?
        - nrb: :thumbsup:
            - We need to include some patches like properly deleting when DeleteItemActions are missing, and fixing include/exclude plugin logic (I don't have a full list)

### Contributor Shoutouts
- [@justenwalker](https://github.com/justenwalker)/Bryson Shepherd (on Slack): [fix: missing results in ListObjects/CommonPrefixes](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/pull/87)
- [@eyenx](https://github.com/eyenx): [[velero] feat(schedule): add annotation templating](https://github.com/vmware-tanzu/helm-charts/pull/199)

# Jan 5, 2021
### Status Updates
-    carlisia
    -    Back from 2 weeks PTO 
    -    This week will be PR reviews and addressing code reviews on my PRs
- bridget
    - Catching up after PTO
    - On community support this week
    - Will pick up work on multiple credentials support again
        - [PR #2403](https://github.com/vmware-tanzu/velero/pull/2403) needs another review
- nrb
    - Also catching up after PTO - need to catch up on opened issues and outstanding PRs
### Discussion Topics
- carlisia
    - are we ready to start with the GitHub Discussion? I started a list of potential categories here: https://hackmd.io/OFFTp_RIRmOQ7xwhxkv0yA
