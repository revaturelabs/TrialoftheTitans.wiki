## Special Considerations

if any

adding objects/fields to the Custom Objects wiki doc 

## Lightning Aura Components

***

### QC Hub Overview

* 

### Interview

* Components
* QCInterview - Main container component for the QCInterview mini-app; stores relevant Cohort, Hero, and Interview data that it received via events from its child components (QCInterviewStartView, QCInterviewQA, QCInterviewEnd) 
* Events

### Inactive Components

* 
* QCInterviewQCNavButtons - Deprecated. Navigation buttons for QCInterviewQA. Reason for deprecation: nav buttons were moved to QCInterviewQA component
* QCInterviewScoreComp - Deprecated. Allows inputting a score for QCInterviewQA. Reason for deprecation: moved to QCInterviewQA
* QCInterviewQCDisplayWeek - Deprecated. Displays week for which the interview is being conducted. Reason for deprecation: moved to QCInterviewQA (too small to be a separate component)

***
guys, please move these into appropriate headers ^^^ after adding description

* CohortButtons
* CohortStatistics
* InterviewHeroEvent
* LaunchInterviewEvent
* QCHubHome

* QCInterviewCohortSelection
* QCInterviewEnd
* QCInterviewFinalized
* QCInterviewHeader
* QCInterviewHeroReview
* QCInterviewHeroReviewAddRowEvent
* QCInterviewHeroReviewDeleteRowEvent
* QCInterviewHeroReviewFlagRow
* QCInterviewQA



* QCInterviewStart
* QCInterviewStartView
* SetWeekEvent
/// Dropdown component that picks 1 week out of the 12 weeks the programs last
* SquadButtons
* StartInterviewEvent
* UpdateCohortEvent
* UpdateQCListEvent
* UpdateStageEvent


## Lightning Web Component - d3 Utilization (inactive)

***

* d3ChartTest
* data.js

## Apex Classes

***


* QCCohortWrapper
* QCHeroWrapper
* QCHubController
* QCHubDataFactory
* QCHubHomeAuraController
* QCInterviewAuraController
* QCInterviewCohortSelectionAuraController
* QCInterviewHeroReviewAuraController
* QCInterviewQAAuraController
* QCInterviewWrapper
* QCSquadWrapper
* 

### Apex Test Classes
* Test_QCHubHomeAuraController
* Test_QCICohortSelectionAuraController
* Test_QCInterviewHeroReviewAuraController
* Test_QCInterviewQAAuraController


