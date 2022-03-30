#  LWC Components Updated by Iteration X

[Back to PortfolioHub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Documentation)

```
KEY: 
✔️: Documentation up to date    
❌: Documentation is outdated 
```
Quick Access
* ✔️portfolioHubHeroInfo
* ✔️aboutMeCMP
* ✔️strengths
* ✔️skills
* ✔️portfolioeducation
* ✔️portfolioexperience
* ✔️honorsAwardsCard
* ✔️lwcprojects

### portfolioHubHeroInfo
Description:
* Implements a lightning-layout to display a question, provide answer input, and  dispatch an answer to the question.

Variables/properties:
* @api parameter: 
  * question
    * Takes data from a Question__c record and stores the data for display

* @track dynamic: 
  * answer
    * An internal representation of the inputted answer to the question
  * displayAnswerGiven
    * A string representation of answer for display

Internal variables/properties:
* display Booleans (if one is true, the rest are false): 
  * displayTextarea, displayRadioGroup, displayInput, displayCheckboxGroup, displayComboBox
    * These Booleans determine which lightning input component is used to display the question. The method used to set one to true also sets the other ones to false ensuring only one type is displayed at a time.

* Arrays for display: 
  * optionsForComboBox, radioCheckboxGroupComboBoxOptions_, answersForComboBox
    * These arrays are used to show the different options to select from for an answer.

* Object for display:  
  * comboBoxAnswersProvided
    * This object allows display of match label-to-choice type questions.

***

### aboutMeCMP
Description:
* This component displays a button for each question in the exam, tracks the state of each question and also jumps to the question that's clicked on

Variables: 
* examQuestionsState
  * array passed in from lwcExamInterview. Used for tracking the state of each exam question

Methods:
* jumpToQuestion
  * method used to create and fire an event that passes the selected question number to lwcExamInterview

***

### strengths
Description:
* This component displays a button to mark the question for reviewing. This button fires an event to lwcExamInterview component. The question will be marked and the question number color listed will be changed.

Variables: 
* none

Methods: 
* handleClick - method used to handle the button click and fire the event.

***

### skills
Description:
* Flags question for trainer review, and marks it in the exam overview.
* Brings up modal to have the test taker select category and leave notes before sending to apex class to mark question. 
* (Note*: Iteration 8 also wanted to use sub category, however due to them not showing it in their presentation it was assumed it was not functional. Therefore, it was not included in this component due to time constraints, but it's a relatively easy add.)

Variables:
* maxNotesLength: max length of notes
* categoryValue: Current value of the catagory list. used to pass into apex to set object field
* categoryList: full lists of the global value set for the category list
* flagNotes: Notes to be passed into apex to set text area on object
* recordId: ID of the current question. 
* flagInProgress: boolean used to track state of object. When recordId is false this will show error when button is clicked
* submitted: Depracated
* noteState: Depracated
* submittedState: Depracated
* objectInfo: used to pull picklist fields to be assigned to a list to be used in the combobox

Classes:
* Question Flag update
  * APEX class to update the question's IsFlagged, Flag Notes, and the Flag_Category__c. 

Fields needed on the Exam question object for functionality:
* Field Label    IsFlagged     ------checkbox
  * API Name    IsFlagged__c
* Field Label    Flag Notes  -------Text Area
  * API Name    Flag_Notes__c 
* Field Label    Flag Category-------picklist
  * API Name    Flag_Category__c

Flag category has a global picklist for these values:
* Formatting
* Missing Info
* Outdated
* Text

***

### portfolioeducation
Description:
* This component displays a countdown timer for the exam based off of the default time limit field on the exam.

Variables:
* examTimeLimit 
  * The time limit (in minutes) passed from parent component.
* timeLeft
  * The countdown timer that displays the remaining time.
* countDownDate 
  * The date and time when the count down will be done.
* timeIntervalInstance
  * The 1 second interval to update timeLeft.

Methods:
* connectedCallback 
  * When component inserted into DOM, call start method after 1 second delay to allow variables time to load.
* start
  * Starts the countdown timer using a 1 second interval:
    1. Get the current time.
    2. Find the difference between countDownDate and current time.
    3. Calculate the time remaining in hours, minutes and seconds.
    4. Update timeLeft.
    5. Check if timer is done, dispatch event to parent.

***

### portfolioexperience
Description:
* This component is a confirmation modal that is used to submit the exam. It opens a modal on a button click that has a title, confirmation message and buttons for cancel and confirm.

Variables:
* isModalOpen
  * Used to track whether the modal is open(true) or closed(false), closed by default.

Following variables are passed by parent component:
* showButtonText
  * Label of the show modal button.
* closeButtonText
  * Alternate text of the close button (X at top right of modal).
* modalHeader
  * The header/title of the modal.
* modalContent
  * The body/content of the modal.
* confirmButtonLabel
  * Label of the confirm modal button.
* closeButtonLabel
  * Label of the close modal button.
* showButtonDisabled
  * Disables the show modal button when true, clickable otherwise.

Methods:
* showModal
  * Sets the isModalOpen property to true, indicating that the Modal is Open.
* closeModal
  * Sets the isModalOpen property to false, indicating that the Modal is Closed.
* handleSubmitClick
  * Sends an event to parent component when show modal button is clicked and shows the modal.
* handleConfirmClick
  * Sends an event to parent component when confirm button is clicked and hides the modal.
* get modalClas
  * Compute the CSS classes of the Modal(popup) based on the value of isModalOpen property.
* modalBackdropClass
  * Compute the CSS classes of the Modal Backdrop(grey overlay) based on the value of isModalOpen property.

***

### honorsAwardsCard
Description: 
* The components will display table of question records and will allow users to add questions to the existing pools.

Variables:
* enableToast : Boolean variable to display toast or not, enableToast=True should work in Lightning Experience.
* mydata : Variable to receive the question list from QuestionTableApexCotroller.
* pools : Variable to receive the pool list from QuestionTableApexCotroller.
* mycolumns : List to display question list table.
* selectedPools : List of pools that are selected for adding questions to pools.
* selectedRows : List of questions that are selected for adding questions to pools.
* searchKeyword : String to send a search target to QuestionTableApexCotroller.
* pageNumber : Specify what page in the question table.
* pageSize : Specify how many questions are displayed in the question table.
* isLastPage : Boolean variable indicate whether the question table is on the last page.
* dataSize : Tracks the number of results on the page

Methods:
* connctedCallback : Sets up initial search of the exams as well as settings maxNum and minNum based on those results
* searchQues : Calls the apex controller imperatively to return the questions matching the search
* pool : Wires the GetPool to the apex controller to retrieve the potential pools you can add
* addQuestion2Pool : Calls the apex controller imperatively to insert the selected questions into the selected pools
* updateSelectedRows : Updates the class property to reflect all the selected questions
* onMultiSelectChange : Updates the class property to reflect all the selected pools
* changePage : Performs validation logic on page changing to ensure proper use of page changing and will also change it
* handleNext : Increases the page by 1 and updates the searched questions pool
* handlePrev : Decreases the page by 1 and updates the searched questions pool
* onSingleSelectChange : Changes the page size and updates the searched questions pool

***

### lwcprojects

Description: 
* Similar to QuestionTableCmp. But instead adding question to the pool, PoolTableCmp will allow user to remove question from the pool
and display list of questions belong to that pool.

Variables:
* enableToast (Boolean) : Boolean variable to display toast or not, enableToast=True should work in Lightning Experience.
* mydata (object) : variable to receive the question list from PoolTableApexCotroller.
* pools (object) : variable to receive the pool list from PoolTableApexCotroller.
* mycolumns (List) : List to display question list table.
* selectedPools (List) : Eventhough it is a list of pools but this list will only store 1 pool selected to display question.
* selectedRows (List) : List of questions that are selected for REMOVING questions to pools.
* searchKeyword (String) : String to send a search target to PoolTableApexCotroller.
* pageNumber (Integer) : specify what page in the question table.
* pageSize (Integer) : specify how many questions are displayed in the question table.
* isLastPage (Boolean) : Boolean variable indicate wheter the question table is on the last page.
* dataSize (Integer) (no use)

Private Methods:
* Init() - Used to initialize the questions table and selection pool list.
* updateSelectedRows() - update selectedRows variable when rows are selected.
* searchQues() - sending search request to server base on searchKeyword.
* displayPoolQues() - update selectedPools and call getData helper to get the questions from a pool.
* UpdateQuestionQuantity() - Update draftValuesMap everytime a user input a number of the question pool.
* onSingleSelectChange () - sending request to server base on the pageSize.
* handlePrev() - go to previous page on the question pools table.
* handleNext() - go to next page on the question pools table.
* delQuestionPool() - sending request to server to REMOVE selected questions to pools selected.

Helper Methods:
* getData - Get all the data base on client  to display questions table .
* getPools - Get all pool list to select.
* delQuesPool - sending request to server to REMOVE selected questions to pools selected.

***



***