# Special Considerations
## Exam_Question__c
### Tip: Use the parser or the question creation flow
The delimiter for Options__c, Correct_Answer_s__c, and Answer_Explanation__c is '||'. This allows a trainer to add as many/as few options as they wish without the need for 30+ different fields (Option_1__c, Option_2__c, etc.). This is done automatically by the Question Creation Flow and the GIFT Import parser and the Question Export controllers. The explanations go in order of the options, i.e.:
* Question_Text__c: The sky is...
* Options__c: Green||Blue||Purple||Yellow
* Correct_Answer_s__c: Blue
* Answer_Explanation__c: No||Correct!||If only...||Definitely not

In this case, 'No' is the answer explanation for Green, 'Correct' is the answer explanation for Blue, etc.

# Lightning Aura Components
### GIFT Import
Description: Used to import files in GIFT format to create exam questions in the database.

Attributes:
* initMessage (String) - A string containing the init message, updated when JS controller has finished receiving initial attribute values from Apex controller.

Private Methods:
* DoInit() - Used to initialize the component with initial Picklist values using the helper.
* HandleUploadFile() - On file upload it uses file reader to get the text file content.
* HandleNext() - Next button handler, sends user to upload page.
* HandleSubmit() - Submit handler, submit file to be processed.
* HandleCancel() - Cancel button handler, cancel file submission.
* HandleChange() - Handle the change of selectedTechnology option.

Helper Methods:
* HandleInit() - Gets technology and titan values for the picklists.
* SplitString() - Split each question in text file into its own object and puts it in a list. Send the list along with titan and technology to ApexController.
* SubmitClick() - Submit button handler, submit the file, clear the text and send user back to first page of wizard. Then use helper to parse questions into objects that will be sent toward ApexController.
* SubmitQuestionList() - Takes the list of questions and titan and passes it to the Apex controller for parsing.

### Exam Creation
Description: Create Exams and creating exam pools assignment to assign questions pools to exam.

Attributes:
* searchKeyword (String) - User search bar string.
* examId (String) - The exam Id of the exam user created.
* numberToPull (Integer[]) - Array of integer, hold number of questions they want to pull from each pool.
* questionPoolMap (Map) - Map with page number as key and list of question pools as value, 10 questions pool each page.
* questionPool (List) - List of question pools currently on display.
* currentPage (Integer) - Current page of the questions pool table.
* isLastPage (Boolean) - Boolean that will be updated when at the last page.
* poolDataColumns (List) - List of columns objects, use to customize question pools(left) lightning datatable.
* questionShow (List) - List of exam questions of the selected pool.
* questionDataColuns (List) - list of columns objects, use to customize exam questions(right) lightning datatable.
* draftValuesMap (Map) - Map with poolId as key, and the amount of questions the user wants from a pool as value.
* examCreated (Boolean) - Used with aura:if to change page.eq

Private Methods:
* Init() - Used to initialize the poolDataColumns and questionDataColumns. Also grab the question pool records.
* ShowQuestionInPool() - Display questions on the right table when a question pool is selected.
* HandleSuccess() - Change display and save examId.
* HandleCreation() - Send information to Aura Controller to create exam pool assignment.
* UpdateQuestionQuantity() - Update draftValuesMap everytime a user input a number of the question pool.
* HandlePrev() - go to previous page on the question pools table.
* HandleNext() - go to next page on the question pools table.

Helper Methods:
* GetQuestionPools(component) - get question pools from server, set page, and set questionPool and Map
* ShowQuestion(component, payload) - get exam questions from server, set questionShow
* CreateExamAssignment(component, draftValuesMap, examId) - send map to server to create exam pool assignment records.

### QuestionTableCmp
Description: The components will display table of question records and will allow users to add questions to the existing pools.
* enableToast (Boolean) : Boolean variable to display toast or not, enableToast=True should work in Lightning Experience.
* objectApi (String) (no use) : contain name of junction object between Exam_Question__c and Question_Pool__c.
* mydata (object) : variable to receive the question list from QuestionTableApexCotroller.
* pools (object) : variable to receive the pool list from QuestionTableApexCotroller.
* mycolumns (List) : List to display question list table.
* selectedPools (List) : List of pools that are selected for adding questions to pools.
* selectedRows (List) : List of questions that are selected for adding questions to pools.
* searchKeyword (String) : String to send a search target to QuestionTableApexCotroller.
* pageNumber (Integer) : specify what page in the question table.
* pageSize (Integer) : specify how many questions are displayed in the question table.
* isLastPage (Boolean) : Boolean variable indicate wheter the question table is on the last page.
* dataSize (Integer) (no use)

Private Methods:
* Init() - Used to initialize the questions table and selection pool list.
* updateSelectedRows() - update selectedRows variable when rows are selected.
* searchQues() - sending search request to server base on searchKeyword.
* onMultiSelectChange() - update selectedPools when pools are selected in selection pool list.
* UpdateQuestionQuantity() - Update draftValuesMap everytime a user input a number of the question pool.
* onSingleSelectChange () - sending request to server base on the pageSize.
* handlePrev() - go to previous page on the question pools table.
* handleNext() - go to next page on the question pools table.
* addQuestion2Pool - sending request to server based on questions selected to pools selected.

Helper Methods:
* getData - Get all the data base on client  to display questions table and pool list.
* addQues2Pool - sending request to server based on questions selected to pools selected.

### PoolTableCmp
Description: Similar to QuestionTableCmp. But instead adding question to the pool, PoolTableCmp will allow user to remove question from the pool
and display list of questions belong to that pool.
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


### HeroResultPage 
Description: Wrapper component for the `HeroResults` and `ExamResultsPoolPage` bundles. It will also retrieve titans and associated exams related to a user.

Attributes:
* examListPanel(Aura.Component[]) - attribute to be used with `createComponents`. Components will be appended to the corresponding markup in `HeroRecordsPage.cmp`.
* titanTabPanel(Aura.Component[]) - attribute to be used with `createComponents`. Components will be appended to the corresponding markup in `HeroRecordsPage.cmp`.
* resultList(List) - Attribute to hold exam results list.
* examResultId(String) - Attribute to hold exam result Id of interest.
* currentPage(String) - Attribute to hold name of current titan selected.
* examClicked(Boolean(false)) - Attribute to hold boolean value that turns true when an exam result is clicked.
* pbpClicked(Boolean(false)) - Attribute to hold boolean value that turns true when a `Pool-by-Pool` button is clicked.
* caClicked (Boolean(false)) - Attribute to hold boolean value that turns true when 'Code Assessment Results" button is clicked.
* titanIdList(List) - Attribute to hold list of Titan Ids related to user.

Controller Methods:
* onInit - calls `helper.init()`
* onExamClick - calls `helper.fireExamIdEvent()`
* onTitanClick - calls `helper.helper.filterExamList()` and `helper.markActiveTab()`
* onBackBtnClick - calls `helper.navBackToExams()`
* onBackDetailBtnClick - calls `helper.navBackToSingleExam()`
* onPbpClick - calls `helper.showPbp()`
* onCAClick - calls `helper.start()`

Helper Methods:
* init 
1. Invokes `getResultList` and `getTitanList` from the Apex controller, hold `resultList` in `resultList(List)`, and `titanId`s in `titanIdList(List)`.
2. Dynamically `createComponents` for individual titans and exam results.
* fireExamIdEvent - Does NOT fire event. Get `ExamId` from click, and sets the `examResultId`, and `examClicked = true`
* filterExamList - Logic for filtering the titans using DOM elements.
* markActiveTab - Logic for marking the active titan tab using DOM elements.
* navBackToExams - Setting the Attributes to show/hide `heroResultsPage` components and `heroResults` component. 
* navBackToSingleExam - Setting the Attributes to show/hide `exam results` components and `Pool-by-Pool` page.
* showPbp - Setting the attribute to show/hide `Pool-by-Pool`.
3. Code Assessment UI
* start - gets data from hero apex result class to be displayed in the card component

### ResultItem cmp
* Lightning record view form to display the fields, this component was put in the hero results page component.

### HeroResultPageController
Description: Apex Controller for HeroResultPage.

Methods:
* getResultList - Returns `List<Exam_Result__c>` related to the user. *Account__r.Name is hardcoded*
* getTitanList - Returns `List<String>` of titan id's related to the user. *Account__r.Name is hardcoded*
* retrieveResults - `Returns List<ID>` of hero apex test results from the object hero apex test result object.

- [x] Tests Written? 
Code Coverage: 100%

### Exam Interview
Description: Allows the Hero to take the Exam. Holder component for each type of Question

Attributes:
* exam(Exam__c) - Holds the Exam Object based on the exam that is clicked
* titan(Titan__c) - Holds the Titan Object based on Titan related to the Exam
* titanName(String) - Name of Titan related to the exam
* prevQuestions(Exam_Question[]) - Holds previous questions (Can be deprecated in next iteration. Not currently being used)
* examQuestions(Exam_Question[]) - Holds all questions for the exam
* questionNumber(Integer) - the questionNumber the Hero is on
* questionAmount(Integer) - the question amount in the exam
* questionsLoaded(Boolean) - holds the true/false value based on if the exam questions are loaded
* examId(String) - holds Id of the Exam that is being taken

Controller Methods:
* assignExam: Makes a call to the AssignExamHelper. Handles the TakeExxamClickedEvent
* loadExamQuestions: On a init, makes a call to the loadExamHelper
* nextClick: On next button click, navigates to the question after questionNumber
* prevClick: On prev button click, navigates to the question before questionNumber
* submitClick: on submit click, submit the exam._** Currently doesn’t send info to the org, extra functionality**_
* setTItan: Not being used can be deleted in the next iteration

Helper Methods:
* assignExamHelper: Gets this information from the TakeExamClickedEvent, which holds the Exam that will be taken, assigns the correct Exam that will be taken by the Hero
* loadExamHelper: Loads the exam questions after pulling the questions from the controller
* navigateToNextQuestion : On next button click, goes to the question after the question the Hero is on
* navigateToPrevQuestion : On prev button click, goes to the questions before the question the Hero is on
* submitExam : On button click, refreshes page on click. _**Added functionality needed.**_ Explained in Future Iterations

### MatchingQuestionType

Description: Component for Matching Type of Question on Exams

Attributes:
* question(Exam_Question__c) - Holds the question object received from the Exam Interview component
* options(String[]) - Holds all of the options to match against to the answers
* answers(String[]) - Holds each of the answers to match with the options
* questionPrompt(String) - Holds the question text related to the question that is sent to component
* heroAnswer(Hero_Answer__c) - Holds the Hero’s answer to the question being answered. More functionality needed. _**Explained in the Future Iterations**_.

Controller Method:
* loadOptions : Loads the Matching Component when initialized

Helper Method:
* loadHelper : Loads the Matching Component with the answers and sets the relevant attributes for the questions.

### NumericalQuestionType

Description: Component for Numerical Type of Question on Exams

Attributes:
* question(Exam_Question__c) - Holds the question object received from the Exam Interview component
* answer(String) - Holds the correct answer for the question
* questionPrompt(String) - Holds the question text related to the question that is sent to component
* heroAnswer(Hero_Answer__c) - Holds the Hero’s answer to the question being answered. More functionality needed. _**Explained in the Future Iterations**_.

### MultiMultipleChoicesQuestion

Description: Component for Multiple Choice with Multiple Answers Type of Question on Exams

Attributes:
* question(Exam_Question__c) - Holds the question object received from the Exam Interview component
* questionPrompt(String) - Holds the question text related to the question that is sent to component
* correctAnswer(String[]) - Holds the correct answer for the question
* checkGroupOptions(String[]) - Holds the values for the choices for the question
* answerChoices(String[]) - Holds the selected choices from the exam taker for the question

Controller Method:
* fetchMultiChoices : Loads the Multiple Choice with Multiple Answers Component when initialized

Helper Method:
* fetchMultiChoices : Loads the Multiple Choice with Multiple Answers Component with the answers and sets the relevant attributes for the questions.

### MultipleChoicesQuestion

Description: Component for Multiple Choice with Multiple Answers Type of Question on Exams

Attributes:
* question(Exam_Question__c) - Holds the question object received from the Exam Interview component
* questionPrompt(String) - Holds the question text related to the question that is sent to component
* correctAnswer(String[]) - Holds the correct answer for the question
* radioGroupOptions(String[]) - Holds the values for the choices for the question
* answerChoices(String[]) - Holds the selected choices from the exam taker for the question

Controller Method:
* fetchMultiChoice : Loads the Multiple Choice Component when initialized

Helper Method:
* fetchMultiChoice : Loads the Multiple Choice Component with the answers and sets the relevant attributes for the questions.

### TrueFalseQuestion

Description: Component for True-False Type of Question on Exams

Attributes:
* question(Exam_Question__c) - Holds the question object received from the Exam Interview component
* questionPrompt(String) - Holds the question text related to the question that is sent to component
* correctAnswer(String[]) - Holds the correct answer for the question
* options(List) - Holds the choices for the question
* value(String) - Holds the select choice from the exam taker for the question

Controller Method:
* fetchTrueFalse : Loads the True-False Component when initialized

Helper Method:
* fetchTrueFalse : Loads the True-False Component with the answers and sets the relevant attributes for the questions.

### ShortAnswerTypeQuestion

Description: Component for Short Answer Type of Question on Exams

Attributes:

* ShortQuestion(String) - Holds the question text related to the question that is sent to component
* ShortAnswer(String) - Holds the correct answer for the question

### EssayAnswerTypeQuestion
Description: Component for Essay Answer Type of Question on Exams

Attributes:

* EssayQuestion(String) - Holds the question text related to the question that is sent to component
* EssayAnswer(String) - Holds the correct answer for the question

### ExamResultsPoolPage
Description: This component calculates the percentage of questions answered correctly for each question pool from the exam results and displays it.

Attributes:

* ExamResultPoolQuestions(Map) - Stores Info to display Pool Name and Percentages
* ExamResultId(String) - Holds Results Id from Exam Results page.

Private Methods:

* DoInit() - retrieves two string lists for future calculations.

Helper Methods:

* CalculatePoolPercentage() - Converts the two list to objects then calculates pool percentage by comparing the objects and updating the value to a new object which is then mapped and stored in the map attribute.

# Apex Classes
### AuraGIFTImportController
Description: This class is used in the GiftImport component. Imports GIFT-formatted file, sorts questions, creates Exam_Question__c

Public Methods:
* ImportFile(List<ExamQuestion> questionList, String titan) - Takes in titan and questionList from Aura controller and passes them on to other methods for parsing. Returns the number of created and updated records.
* SortQuestions(List<ExamQuestion> examQuestionList) - Sorts the questions taken in from the Aura component based on their types.
* CreateRecords(Map<String,List<ExamQuestion>> sortedQuestions, String titan) - Upserts Exam_Question__c records from sorted exam questions.
* HandleInit() - Grabs list of titan and technology names and Ids and returns them to the GiftImport helper.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 100%

### AuraGIFTImportController
Description: This class is used in the GiftImport component. Used to hold data imported from the GiftImport Aura component.

Variables:
* qTitle: Holds the Question Title.
* qText: Holds the Question Text.
* qAnswer: Holds the Question Answer.


### ExportQuestionController
Description: This class is used to format questions to export into GIFT format. It takes the current exam_question__c the class is being called from and formats it accordingly.

Public Methods:
* export(Exam_Question__c currentExamQuestion) - takes the current exam question and checks  1. if it is a Missing Word question 2. what type of question it is and calls the method that formats that specific question type 
* formatMultipleChoiceQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - Formats Multiple Choice, Missing word questions. Takes in the current exam_question__c and the substring before and after the delimeter for missing word questions
* formatMultipleChoiceQuestion(Exam_Question__c question) - formats multiple choice questions, takes in one parameter of the current question
* formatMultipleChoiceQuestionMultipleAnswers(Exam_Question__c question) - formats multiple choice questions with multiple answers 
* formatMultipleChoiceQuestionMultipleAnswersMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats multiple choice questions with multiple answers that are also missing word questions. It translates the question to GIFT format using the before and after substrings.
* getCorrectAnswers(Exam_Question__c question) - formats the correct answers depending on the answer explanations (whether they exist, how many) - best for short answer and questions where there are no options but multiple correct answers listed 
* getAnswerFormat (Exam_Question__c question) - formats all answers in multiple choice based on the options and the format of the answer explanations
* getAnswersMultiSelect (Exam_Question__c question) - formats all the answers for a multiple choice/multi select question based on the question parameter
* formatTrueFalseQuestion(Exam_Question__c question) - takes in one exam_question__c parameter and formats into True/False GIFT format
* formatTrueFalseQuestionMW (Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats true/false and missing word questions, takes in the current exam_question__c and the substrings before and after the delimeter as parameters
* formatMatchingQuestion(Exam_Question__c question) - formats matching questions in GIFT format 
* formatMatchingQuestionMW (Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats matching questions with missing word delimeter and checkbox set to true
* formatShortAnswerQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats fill in the blank questions aka short answer with missing word
* formatNumericalQuestion(Exam_Question__c question) - formats questions with numerical answers
* formatNumericalQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats numerical questions that also have missing word
* formatShortAnswerQuestion(Exam_Question__c question) - formats short answer questions that are not fill in the blank
* formatEssayQuestion(Exam_Question__c question) - formats essay questions ( ones that are short answer but do not have 'correct answers' listed because they're to be checked manually
* formatEssayQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - essay question with the missing word checkbox checked 
* formatQuestions(List <String> questions) - takes in a list of questions and formats them into a string with a newline/linebreak between each question
* getCorrectAnswer(Exam_Question__c question) - gets correct answer in the case where there is only one to be appended eg.) True/False
* createFile() - action on the ExportQuestion Visualforce page which generates a file of the question where the 'Export Questions' button is selected on the exam question page.  The file contains the question in GIFT format and can be viewed from the user's reocrd detail page under the 'People' tab.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 100%

### ExportQuestionPoolController
Description: This class is used to format a question pool of questions to export into GIFT format. It takes the current question pool the class is being called from and finds all question assignments associated with it to then collect all exam questions associated with the current question pool.

Public Methods:
* export(Exam_Question__c currentExamQuestion) - takes the current exam question and checks  1. if it is a Missing Word question 2. what type of question it is and calls the method that formats that specific question type 
* formatMultipleChoiceQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - Formats Multiple Choice, Missing word questions. Takes in the current exam_question__c and the substring before and after the delimeter for missing word questions
* formatMultipleChoiceQuestion(Exam_Question__c question) - formats multiple choice questions, takes in one parameter of the current question
* formatMultipleChoiceQuestionMultipleAnswers(Exam_Question__c question) - formats multiple choice questions with multiple answers 
* formatMultipleChoiceQuestionMultipleAnswersMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats multiple choice questions with multiple answers that are also missing word questions. It translates the question to GIFT format using the before and after substrings.
* getCorrectAnswers(Exam_Question__c question) - formats the correct answers depending on the answer explanations (whether they exist, how many) - best for short answer and questions where there are no options but multiple correct answers listed 
* getAnswerFormat (Exam_Question__c question) - formats all answers in multiple choice based on the options and the format of the answer explanations
* getAnswersMultiSelect (Exam_Question__c question) - formats all the answers for a multiple choice/multi select question based on the question parameter
* formatTrueFalseQuestion(Exam_Question__c question) - takes in one exam_question__c parameter and formats into True/False GIFT format
* formatTrueFalseQuestionMW (Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats true/false and missing word questions, takes in the current exam_question__c and the substrings before and after the delimeter as parameters
* formatMatchingQuestion(Exam_Question__c question) - formats matching questions in GIFT format 
* formatMatchingQuestionMW (Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats matching questions with missing word delimeter and checkbox set to true
* formatShortAnswerQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats fill in the blank questions aka short answer with missing word
* formatNumericalQuestion(Exam_Question__c question) - formats questions with numerical answers
* formatNumericalQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - formats numerical questions that also have missing word
* formatShortAnswerQuestion(Exam_Question__c question) - formats short answer questions that are not fill in the blank
* formatEssayQuestion(Exam_Question__c question) - formats essay questions ( ones that are short answer but do not have 'correct answers' listed because they're to be checked manually
* formatEssayQuestionMW(Exam_Question__c question, String beforeSubstring, String afterSubstring) - essay question with the missing word checkbox checked 
* formatQuestions(List <String> questions) - takes in a list of questions and formats them into a string with a newline/linebreak between each question
* getCorrectAnswer(Exam_Question__c question) - gets correct answer in the case where there is only one to be appended eg.) True/False
* createFile() - action on the ExportQuestionPool Visualforce page which generates a file of the question where the 'Export Questions' button is selected on the question pool page.  The file contains the quesiton pool's questions in GIFT format and can be viewed from the user's reocrd detail page under the 'People' tab.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 100%

### ExamCreationAuraController
Description: This class is used in the ExamCreation component. 

Public Methods:
* GetQuestionPool(String searchKeyword) - Get question pools, get all pools on init and then again when user interact with search bar.
* GetExamQuestions(Id poolId) - Get Exam Questions in a pool.
* CreateExamAssignment(String examId, Map<Id, Integer> poolAndNumber) - Create exam pool assignment records.

Private Methods:
None

Nested Class: 
* QuestionPoolWrapper - Use to send back only relevant information to the client side.

- [x] Tests Written?

Code Coverage: 100%

### MultiSelectFlowValues
Description: This class is has one invocable method to use in the question creation flow, for parsing multiple select picklists. 

Invocable Method: 
* CheckValues(List<String> values) - In order to be invocable it has to accept a list, this takes that list an parses out a the individual values from a multi select picklist

- [X] Tests Written?

Code Coverage 100%

### ### RemoveMultiselectBars
Description: This class has one invocable method to use in the question creation flow, for removing excess bars added as a part of the multi-select process.

Invocable Method:
* RemoveBars(List<String> OneStringList) - In order to be invocable it has to except a list and that list will only contain one string, which this method will remove the ending bars in that are added as a part of the flow's process

- [X] Tests Written?

Code Coverage 100% 

### ExamInterviewApexController
Description: Pulls the Questions for the Exam Interview Component. Currently just pulls from questions Exam_Questions_c based on whether the Titan__c is null. Further implementation needed. _**Explained in Future Iterations.**_

@AuraEnabled
examFinder(String examId) - Finds all the questions for the exam that will be taken by the Hero. Further implementation needed. _**Explained in Future Iterations.**_

- [X] Tests Written?

Code Coverage 100%

### ExamResultsPoolPageAuraController
Description: SOQL query methods to retrieve required data to calculate pool percentages. 

Public Methods: 
* GetAllExamResultPoolQuestions(String examResultId)- Retrieves all questions and the pool name they are in from the current exam results. 
* GetCorrectExamResultPoolQuestions(String examResultId)- Retrieves all questions answered correctly and the pool name they are in from the current exam results.

Private Methods:
None

- [X] Tests Written?

Code Coverage 100%


# Exam Hub Visualforce Pages Documentation
### ExportQuestions.vfp
*Displays a message when the question has been exported and calls the createFile() action to create the 

Controllers and Extensions:
*Standard Controller to Exam_Question__c in order to place custom button on record-detail page 
*ExportQuestionsController extension 



# Flows
### Question Creation Wizard
Description: This is a screen flow designed to walk the user through the process of creating a question so that it can be proerly parsed for export, and meets the standardized format for the fields according to the question type
Elements:
* QuestionFlowHelper__c, an object that is created and then deleted within the process of the flow, in order to display dynamic picklists for selecing the answers in Mulitple choice and Multiple Choice - multiple answers type questions.
* MultiSelectFlowValues - Apex Class with one invocable method
* CheckValues - invocable method within the MultiSelectFlowValues Class, in order to parse out the values from the Multiselect Picklist
* RemoveMultiSelectBars - Apex Class with one invocable method RemoveBars
* RemoveBars - invocable method in order to remove the last set of bars that happens as a result of combining all the answers into a single value from the multi-select picklist and CheckValues method.
Format:
* Deletion of any left over picklist elements that could be residual in case the flow was exited early
* Welcome screen and assignment of the Title, Question Type, Body and Titan, with a checkbox for the assignment of the Missing Word Field and validation for the body based on that
* Depending on the Question type, a decision on if or how the options and answers are collected. 
* For either multiple choice type, enter a couple of loops that will allow you to input options that are saved in the QuestionFlowHelper object, this process is skipped if you already had an option with the same name, this is accomplished by checking against the get records and loop alongside the descion node, and necessary so that when the previous button is pressed, you don't get muliples of the same value in the resulting picklist.
* For multi-select picklists, the two invocable apex methods are used to parse the results and save them with the proper format
* For the True-false question type, a screen with a checkbox is shown for the correct answer. 
* For essay, skip to the final assignments
* For matching, a looping process that allows you to set any number of options with a corresponding correct answer
* For short answer, a looping process that allows you to input any number of correct answers.
* For numerical, a screen that allows the user to input the correct answer. 
* Every option leads to the screen

# Processes
### AssignExams
Description: This process is launched when an Exam_Result__c record is created or updated and automatically assigns exams to heroes.

Criteria:
* Exam Passed and Next Exam Ready - The Pass__c checkbox field on the Exam_Result__c object is set to true, the Status__c field is set to "Completed", and the Next_Exam__c field on the related Exam__c object exists (i.e. is not null).
* Exam Failed - The Pass__c checkbox field on the Exam_Result__c object is set to false and the Status__c field is set to "Completed".

Immediate Actions:
* New Exam Assignment - Create a new Exam_Result__c record with the Account__c field equal to that of the record that triggered the process and the Exam__c field equal to the Next_Exam__c field of the Exam__c record related to the Exam_Result__c record that triggered the process, and the Status__c field equal to "Assigned".
* Reassign Exam - Create a new Exam_Result__c record with the Account__c, Exam__c, Passing_Grade_Override__c, and Time_Limit_Override__c fields equal to that of the Exam_Result__c record that triggered the process, the Graded__c field set to false, and the Status__c field set to assigned.

# Apex Triggers
### ExamResultTrigger
Description: Trigger for the Exam_Result__c object. Fires on before insert and before update.

#### ExamResultTriggerHandler
Description: Handler class for the ExamResultTrigger trigger

Public Methods:
* PreventDuplicateExams - If an Exam_Result__c record that is being inserted or updated to have its Status__c field set to "Assigned", but a record corresponding to the same Exam__c record and same Account_c record already has its status set to "Assigned", set the status of the new record to "Unassigned".