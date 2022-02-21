# Aura Components

[Back to QC Hub and Interview](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Documentation)

## Lightning Aura Components _within QC Hub_

* QCHubHome - Main component for the QCHub home page - contains CohortButtons and CohortStatistics, and manages and distributes data accordingly
* CohortButtons - Provides a list of buttons for each Cohort which, when pressed, will set the active cohort. Should ultimately be used to display d3 charts for each active cohort (will need to add QC_Interview__c to the list of data that is queried by QCHubHomeAuraController through the server call in QCHubHome's LoadCohortData helper function, this can be done directly via parent-to-child query on the cohort object)
* CohortStatistics - Component that contains the button for launching an interview with the selected Cohort, and should ultimately be used to house separate d3 charts when a specific cohort is selected (see note on CohortButtons above)
* UpdateCohortEvent - Launched from CohortButtons, to communicate the selected cohort to QCHubHome. QCHubHome's handler then initiates a server call that will set the designated cohort in its SelectedCohort attribute.
* LaunchInterviewEvent - Fired by QCHubHome to start an interview with a particular Cohort. This is what triggers page navigation using the page reference in QCHubHome's JS helper, which then stores the relevant QCCohortWrapper in sessionStorage.

## Lightning Aura Components _within Interview_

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

* QCInterviewQCNavButtons - Deprecated. Navigation buttons for QCInterviewQA. Reason for deprecation: nav buttons were moved to QCInterviewQA component
* QCInterviewScoreComp - Deprecated. Allows inputting a score for QCInterviewQA. Reason for deprecation: moved score markup and code to QCInterviewQA (simple event-based communication requires firing an event each time '+' or '-' is pressed. Another option could be Lightning Aura's data binding feature.)
* QCInterviewQCDisplayWeek - Deprecated. Displays week for which the interview is being conducted. Reason for deprecation: moved to QCInterviewQA (too small to be a separate component)
* QCInterviewStart - Deprecated. Previous version of QCInterviewStartView. Reason for deprecation: creation of QCInterviewStartView
* QCInterviewHeader - Deprecated. Contains markup for the header. Reason for deprecation: markup was moved into QCInterview.cmp (Note: This could actually be reinstated, to clean up and modularize the code. Make sure the markup matches the header markup in QCInterview.cmp, and pass in the stage as an attribute)

