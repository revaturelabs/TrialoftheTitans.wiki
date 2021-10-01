# Special Considerations
## Exam_Question__c
### Tip: Use the parser or the question creation flow
The delimiter for Options__c, Correct_Answer_s__c, and Answer_Explanation__c is '||'. This allows a trainer to add as many/as few options as they wish without the need for 30+ different fields (Option_1__c, Option_2__c, etc.). This is done automatically by the Question Creation Flow and the GIFT Import parser and the Question Export controllers. The explanations go in order of the options, i.e.:
* Question_Text__c: The sky is...
* Options__c: Green||Blue||Purple||Yellow
* Correct_Answer_s__c: Blue
* Answer_Explanation__c: No||Correct!||If only...||Definitely not

In this case, 'No' is the answer explanation for Green, 'Correct' is the answer explanation for Blue, etc.


## [Lightning Aura Components](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Documentation#lightning-aura-components)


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