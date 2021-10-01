**Note:** if the name doesn't have lwc in front of it, it's possible the documentation was not updated

**Note to any editor:** if you change a header name you should change the quick access links accordingly

[Back to Exam Hub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Documentation)

Quick Access
* [EssayAnswerTypeQuestion](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#essayanswertypequestion)
* [Exam Creation](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#exam-creation)
* [Exam Interview](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#exam-interview)
* [lwcExamResultsPoolPage](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#lwcexamresultspoolpage)
* [GIFT Import](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#gift-import)
* [HeroResultPage](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#heroresultpage)
* [HeroResultPageController](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#heroresultpagecontroller)
* [MatchingQuestionType](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#matchingquestiontype)
* [MultiMultipleChoicesQuestion](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#multimultiplechoicesquestion)
* [MultipleChoicesQuestion](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#multiplechoicesquestion)
* [NumericalQuestionType](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#numericalquestiontype)
* [PoolTableCmp](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#pooltablecmp)
* [QuestionTableCmp](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#questiontablecmp)
* [ResultItem cmp](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#resultitem-cmp)
* [ShortAnswerTypeQuestion](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#shortanswertypequestion)
* [TrueFalseQuestion](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components#truefalsequestion)




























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

### lwcExamResultsPoolPage
Description: This component calculates the percentage of questions answered correctly for each question pool (not question) from the exam results and displays it.

Parameters:
* recordId - If this page is within the Exam results tab, it should work fine, otherwise you should pass an ID to either recordID or examResultId (I don't actually know, examResultId is assigned the value of recordID which is gathered from the parent via @api)

Javascript Methods:
* ConnectedCallback() - the initializer
* correctAnswerPool() - a method wired to GetCorrectExamResultPoolQuestions from an Apex Class: ExamResultsPoolPageAuraController. It collects the correct questions and stores them
* allAnswerPool() - a method wired to GetAllExamResultPoolQuestions from an Apex Class: ExamResultsPoolPageAuraController. It collects all the questions and stores them
* CalculatePoolPercentage() - Converts the two list to objects then calculates pool percentage by comparing the objects and updating the value to a new object which is then mapped and stored in the map attribute.
* ToggleExamPoolPercentage() - SUPPOSED TO: toggle vilibility of the pool percentages : NOT FUNCTIONING

To view the component you must add to your org:
1. questions (more than one)
2. question pools (more than one)
3. exam
4. question assignments (assign questions from each pool to the exam)
5. hero answers (several both right and wrong from each pool)