### What we know

* ResearchKit wrapped around larger AppCore
* Potential alternative backend to sage: https://github.com/mdsol/MORK
  * http://lists.apple.com/archives/researchkit-dev/2015/May/msg00008.html
* Mailing list archives
  * http://lists.apple.com/archives/researchkit-dev
  * http://lists.apple.com/archives/researchkit-users/

### Questions

* If sage bionetworks is replaced, would you still be able to use much of ResearchKit (modules, consent, etc)?
* Exactly how much does it take to replace sage? Seems very coupled to ORK/AppCore right now, but should verify.

Implementation

* How to use \_internal.h ResearchKit classes? (see how AppCore / Parkinson's medicine task do it)
* How to send results with networking?



---


Docs

* http://researchkit.github.io/docs/index.html
* http://researchkit.github.io/docs/docs/Survey/CreatingSurveys.html
* http://researchkit.github.io/docs/docs/ActiveTasks/ActiveTasks.html

Getting started

* Integrate ResearchKit into a basic app following README.md (use podfile to install, add bridging header)
* Review https://github.com/ResearchKit/ResearchKit/tree/master/samples/ORKCatalog

AppCore

* https://github.com/ResearchKit/AppCore
* Adding tasks: /App/Resources/JSONs/APHTasksAndSchedules.json

Sage Bionetworks data backend

* https://sagebionetworks.jira.com/wiki/display/BRIDGE/Bridge+REST+API
* https://github.com/Sage-Bionetworks/Bridge-iOS-SDK

How data is stored (AsthmaHealth) 

* APCBaseTaskViewController.m ORKOrderedTaskDelegate taskViewController didFinishWithReason
* APCBaseTaskViewController.m processTaskResult
  * Stores result (ORKTaskViewController result:ORKTaskResult (_managedResults?)) as an archived file with APCDataArchiver
* APCBaseTaskViewController.m storeInCoreDataWithFileName
* APCDataMonitor+Bridge.m batchUploadDataToBridgeOnCompletion

ShareTheJourney - loading tasks

* APCAppDelegate.m loadStaticTasksAndSchedulesIfNecessary
* APCDataSubstrate+CoreData.m loadStaticTasksAndSchedules
  * APCTask+AddOn.m createTasksFromJSON
  * APCSchedule createSchedulesFromJSON

Creating a pre-built task

* TaskListViewController.swift didSelectRowAtIndexPath

```
let taskViewController = ORKTaskViewController(task: ORKOrderedTask.twoFingerTappingIntervalTaskWithIdentifier(...), taskRunUUID: nil)
...
presentViewController(taskViewController, animated: true, completion: nil)
```

mPower medication task

* APCMedicationTrackerTaskViewController
* APCMedicationTrackerCalendarViewController