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
* UpdateCohortEvent - Launched from CohortButtons, to communicate the selected cohort to QCHubHome. QCHubHome's handler then initiates a server call that will set the designated cohort in its SelectedCohort attribute.
* LaunchInterviewEvent - Fired by QCHubHome to start an interview with a particular Cohort. This is what triggers page navigation using the page reference in QCHubHome's JS helper, which then stores the relevant QCCohortWrapper in sessionStorage.

### Interview

Components
* QCInterview - Main container component for the QCInterview mini-app: stores, manages, and distributes relevant Cohort, Hero, and Interview data that is received via events from its child components (QCInterviewStartView, QCInterviewQA, QCInterviewEnd). Manages logic for which component is to be displayed and interacted with by the user based on its Stage attribute - updated via UpdateStageEvent. 3 stages of the QC Interview process - Start, Interview, and End
* QCInterviewStartView - Child component of QCInterview. Container component for all 'Start' stage-related components and functionality. Contains QCInterviewCohortSelection. 
* QCInterviewCohortSelection - Child component of QCInterviewStartView, contains markup and code for the table that displays a list of heroes with an 'Interview' button next to each one.
* QCInterviewQA - Child component of QCInterview. Component related to all 'Interview' (QA) stage-related components and functionality (currently no child components). Contains question text area, hero answer text area, and score box, as well as displaying the week and current hero. Responsible for question deck-related logic (JS controller and helper). 'Next' button iterates through questions, whereas 'Finish' button finishes the QA session and uses UpdateStageEvent to set the current stage to 'End'
* QCInterviewEnd - Child component of QCInterview. Container component for all 'End' stage-related components and functionality. Contains QCInterviewHeroReview.
* QCInterviewHeroReview - Child component of QCInterviewEnd. Currently displays information about flags and hero answers, as well as having the button that submits the interview?


Events
* UpdateStageEvent - launched from a child component of QCInterview when a button that should go to the next step of the process is pressed. QCInterview then updates its 'Stage' attribute, which affects which heading is highlighted and which component is displayed.
* SetWeekEvent - launched from QCInterviewCohortSelection, handled by QCInterview to set the week the current interview will be conducted for
* InterviewHeroEvent - This is fired from QCInterviewCohortSelection, and is handled by its parent component - QCInterviewStartView - when a hero is selected, passing that information to QCInterviewStartView. QCInterviewStartView then uses StartInterviewEvent to send the selected hero and week to QCInterview (note: this process can be optimized and improved - see notes at the bottom of this page)
* StartInterviewEvent - Launched from QCInterviewStartView when InterviewHeroEvent is launched from QCInterviewCohortSelection, sending the record of the selected hero to QCInterview


* Flag-related events for QCInterviewHeroReview - Flags created during QC Interview
** QCInterviewHeroReviewAddRowEvent
** QCInterviewHeroReviewDeleteRowEvent
** QCInterviewHeroReviewFlagRow
** CreateFlag

### Inactive Components

* 

* QCInterviewQCNavButtons - Deprecated. Navigation buttons for QCInterviewQA. Reason for deprecation: nav buttons were moved to QCInterviewQA component
* QCInterviewScoreComp - Deprecated. Allows inputting a score for QCInterviewQA. Reason for deprecation: moved score markup and code to QCInterviewQA (simple event-based communication requires firing an event each time '+' or '-' is pressed. Another option could be Lightning Aura's data binding feature.)
* QCInterviewQCDisplayWeek - Deprecated. Displays week for which the interview is being conducted. Reason for deprecation: moved to QCInterviewQA (too small to be a separate component)
* QCInterviewStart - Deprecated. Previous version of QCInterviewStartView. Reason for deprecation: creation of QCInterviewStartView
* QCInterviewHeader - Deprecated. Contains markup for the header. Reason for deprecation: markup was moved into QCInterview.cmp (Note: This could actually be reinstated, to clean up and modularize the code. Make sure the markup matches the header markup in QCInterview.cmp, and pass in the stage as an attribute)

***
guys, please move these into appropriate headers ^^^ after adding description


* QCInterviewFinalized


/// Dropdown component that picks 1 week out of the 12 weeks the programs last
* SquadButtons
* UpdateQCListEvent



## Lightning Web Component - d3 Utilization (inactive)

***

* d3ChartTest
* data.js

## Apex Classes

***


* QCCohortWrapper - Main data structure for retrieving cohort data. Contains cohort (Cohort__c sObject), squadMap (Map<String, List<Account>> - maps squad names to the list of heroes in each squad), and heroList (List<Account>).


* QCHubDataFactory - Test data factory class. Used in test classes, and can also be used to add data to the org to work with. Creates a single cohort, with a specified name, 20 heroes for that cohort (based on the prefix provided), adds 1 interview for each hero, and creates 5 QC_Question_Answer__c's for each interview. Current limitations: 1) Does not add a score to QC_Interview__c, 2) Does not account for squads or teams.
* QCHubHomeAuraController - Responsible for retrieving a Cohort list (on init) and a QCCohortWrapper (on Cohort selection in CohortButtons) for displaying analytics and conducting interviews. Note: QC_Interview__c records will need to be queried in the LoadCohortData method in order to display detailed analytics per-cohort.

* QCInterviewCohortSelectionAuraController
* QCInterviewHeroReviewAuraController
* QCInterviewQAAuraController - The method for getting decks relies on the Week of the deck. By choosing the week that the hero is being interviewed, you will get a conglomeration of the questions for that week from the various decks questions created for that week.
* QCInterviewAuraController - Deprecated.
* QCHubController - Deprecated. Previous Apex controller for QCHubHome. Replaced with QCHubHomeAuraController.
* QCSquadWrapper - Deprecated. Contains squad (Squad__c), and heroes (List<Account>) - originally intended to store a list of heroes with the squad that they are in (Account is not currently mapped to Squad__c). Could be revived, if desired.
* QCInterviewWrapper - Deprecated. Contains qcInt (QC_Interview__c) and interviewQA (List<QC_Question_Answer__c>). Originally intended to serve as part of a massive CohortWrapper class that could store all possible data about a cohort, a list of which would be retrieved on init in QCHubHome to display QC statistics and analytics across all cohorts - removed in favor of using roll-up summary fields on Cohort__c, changing QC_Interview__c's lookup relationship to Cohort__c to a master-detail, and retrieving individual cohort data when a cohort is selected.
* QCHeroWrapper - Deprecated.
* 

### Apex Test Classes
* Test_QCHubHomeAuraController
* Test_QCICohortSelectionAuraController
* Test_QCInterviewHeroReviewAuraController
* Test_QCInterviewQAAuraController


End-of-Project Ideas, Thoughts, and Notes on Future Development:

* Info & Display panels could be added to the interview process, displaying relevant information about the hero (Past scores? Exam scores?)
* Data and functionality related to squads could be expanded. QCCohortWrapper (main data structure class for Cohort data that's passed in from the server) already has a squadMap member variable that maps squad names to a list of heroes in that squad; this could either be changed to a Squad__c object (not sure whether or not that will work in JavaScript methods) or Squad Id, or left as is, to retrieve heroes that are in a particular squad. Conversely, depending on what's required, a map could be used to retrieve squad names for heroes. An <Id, Id> map could also simply be used between a list of all heroes in the cohort, and a list of squads in the cohort We did not get around to implementing any squad-related functionality, but based on our work thus far some form of map would probably be the best way to connect heroes with their respective squads.
Further note: Previous versions of QCCohortWrapper used a sub-wrapper class called QCSquadWrapper to store a squad and list of heroes in that squad, but this might make it difficult to iterate over when it comes to lightning aura tables. Maps are probably the best option.
* sessionStorage is currently used to pass cohort data from QCHubHome to QCInterview when the interview is launched. This may or may not be reliable for large data sets, and it *may* prove better to pass an ID and retrieve cohort data via an additional server call. On the other hand, this increases server calls - somewhat unnecessarily
* Given enough experience with d3, some very fantastic, useful, and informative visual displays could be created on QCHubHome. The backend for retrieving, storing, and working with this data is (mostly) there - <aura:if> could be used to display/hide CohortStatistics, depending on whether or not a cohort has been selected, and display overall data instead. Since the selection made by CohortButtons determines which specific set of records is retrieved from the server (but the type of records is the same), d3 method(s) can be written that will display data from those records in charts
* QCInterviewCohortSelection could simply launch InterviewHeroEvent, causing handlers on QCInterviewStartView to fire UpdateStageEvent and SetWeekEvent, and then propagate to QCInterview to set the hero there instead of the current process (CohortSelection launches InterviewHeroEvent and UpdateStageEvent, then StartView launches SetWeekEvent and StartInterviewEvent, somewhat redundantly)
* It may be possible to implement score auto-calculation by using a record page - the pagereference in QCInterviewEnd already routes to a record page for the finished interview, which displays a score; this can be edited directly on the page, and validation rules can be used to enforce providing a reason for the override. The score could be auto-calculated in the Apex call when it is sent to the database, or in a JS method before that. However, this still leaves flag implementation and re-routing back to the hero selection screen: flags could be added as a related list on the lightning page, while rerouting may require overriding a button or using Lightning App Builder.
