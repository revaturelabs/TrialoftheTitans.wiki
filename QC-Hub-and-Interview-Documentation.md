## Special Considerations

if any

adding objects/fields to the Custom Objects wiki doc 

## Lightning Aura Components

***

### QC Hub Overview

* 
* QCHubHome - Main component for the QCHub home page - contains CohortButtons and CohortStatistics, and manages and distributes data accordingly
* CohortButtons - Provides a list of buttons for each Cohort which, when pressed, will set the active cohort. Should ultimately be used to display d3 charts for each active cohort (will need to add QC_Interview__c to the list of data that is queried by QCHubHomeAuraController through the server call in QCHubHome's LoadCohortData helper function, this can be done directly via parent-to-child query on the cohort object)
* CohortStatistics - Component that contains the button for launching an interview with the selected Cohort, and should ultimately be used to house separate d3 charts when a specific cohort is selected (see note on CohortButtons above)

### Interview

* Components
* QCInterview - Main container component for the QCInterview mini-app: stores, manages, and distributes relevant Cohort, Hero, and Interview data that is received via events from its child components (QCInterviewStartView, QCInterviewQA, QCInterviewEnd). Manages logic for which component is to be displayed and interacted with by the user based on its Stage attribute - updated via UpdateStageEvent.
* QCInterviewStartView - Child component of QCInterview. Contains QCInterviewCohortSelection. 
* QCInterviewCohortSelection - Child component of QCInterviewStartView, contains markup and code for the table that displays a list of heroes with an 'Interview' button next to each one.


* Events
* UpdateStageEvent - launched from a child component of QCInterview when a button that should go to the next step of the process is pressed. QCInterview then updates its 'Stage' attribute, which affects which heading is highlighted and which component is displayed.
* SetWeekEvent - launched from QCInterviewCohortSelection, handled by QCInterview to set the week the current interview will be conducted for

### Inactive Components

* 
* QCInterviewQCNavButtons - Deprecated. Navigation buttons for QCInterviewQA. Reason for deprecation: nav buttons were moved to QCInterviewQA component
* QCInterviewScoreComp - Deprecated. Allows inputting a score for QCInterviewQA. Reason for deprecation: moved score markup and code to QCInterviewQA (simple event-based communication requires firing an event each time '+' or '-' is pressed. Another option could be Lightning Aura's data binding feature.)
* QCInterviewQCDisplayWeek - Deprecated. Displays week for which the interview is being conducted. Reason for deprecation: moved to QCInterviewQA (too small to be a separate component)
* QCInterviewStart - Deprecated. Previous version of QCInterviewStartView. Reason for deprecation: creation of QCInterviewStartView
* QCInterviewHeader - Deprecated. Contains markup for the header. Reason for deprecation: markup was moved into QCInterview.cmp (Note: This could actually be reinstated, to clean up and modularize the code. Make sure the markup matches the header markup in QCInterview.cmp, and pass in the stage as an attribute)

***
guys, please move these into appropriate headers ^^^ after adding description



* InterviewHeroEvent
* LaunchInterviewEvent



* QCInterviewEnd
* QCInterviewFinalized

* QCInterviewHeroReview
* QCInterviewHeroReviewAddRowEvent
* QCInterviewHeroReviewDeleteRowEvent
* QCInterviewHeroReviewFlagRow
* QCInterviewQA






/// Dropdown component that picks 1 week out of the 12 weeks the programs last
* SquadButtons
* StartInterviewEvent
* UpdateCohortEvent
* UpdateQCListEvent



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


