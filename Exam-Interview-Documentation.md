***
# Iteration X (New)

## Exam Interview LWC Component Documentation
   * ## [Lightning Web Components](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components)

## Exam Interview Aura Component Documentation
   * ## [Lightning Aura Components](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Aura-Components) _depricated?_

## Exam Interview Apex Class Documentation
   * ## [Apex Classes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Apex-Classes)

## Notes

***
#  Previous Iterations
<details>

<summary>Click Me!</summary>

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 8 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> 
#### Exam Question Flag Package Component Dependency Chart
![](https://i.imgur.com/xSBThXk.png)

***
## [Lightning Web Component](https://github.com/revaturelabs/TrialoftheTitans/wiki/Question-Flag-Lightning-Web-Component) <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> Iteration 8 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" />

## [Apex Classes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Question-Flag-Apex-Classes)

## Processes
### QuestionProcess
Description: This process is launched when an Exam_Question__c record is created and sends them to be approval process.

## Approval Process
### NewQuestionApprovalProcess
Description: This approval process assigns a new question to the Queue: Proofread. When the "Proofreader" approves it, it is then sent to the Queue: Format for approval. When the "Formatter" approves it, the question is then sent to the Queue: Final. Once the "Final Approver" approves of the question, the question is added into the question bank.

### FlaggingApprovalProcess
Description: This approval process assigns a question that was flagged to the Queue: Final. If the "Final Approver" approves of the question, it is sent back into the question bank. If not, the question is not inserted back into the question bank.

## Path
### QualityAssurancePath
Description: This path will update alongside the Approval Process to display how far along a newly submitted question is in the process.

***

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> 
#### Exam Package Component Dependency Chart

<a href="https://ibb.co/cxBV2V0"><img src="https://i.ibb.co/3k3QSQ2/Exam-Package-Component-Dependencies.png" alt="Exam-Package-Component-Dependencies" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'>upload images</a><br />


***

###  Previous Iterations 

**Note:** you may need to add questions to see any functionality. here is a quick tutorial on adding questions through the "import questions"

The delimiter for Options__c, Correct_Answer_s__c, and Answer_Explanation__c is '||'. This allows a trainer to add as many/as few options as they wish without the need for 30+ different fields (Option_1__c, Option_2__c, etc.). This is done automatically by the Question Creation Flow and the GIFT Import parser and the Question Export controllers. The explanations go in order of the options, i.e.:
* Question_Text__c: The sky is...
* Options__c: Green||Blue||Purple||Yellow
* Correct_Answer_s__c: Blue
* Answer_Explanation__c: No||Correct!||If only...||Definitely not
    * In this case, 'No' is the answer explanation for Green, 'Correct' is the answer explanation for Blue, etc.


## [Lightning Aura Components](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Aura-Components) _depricated?_
## [Lightning Web Components](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Lightning-Web-Components) <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> Updated Iteration 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" />
## [Apex Classes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Hub-Apex-Classes)


## Exam Hub Visualforce Pages Documentation
### ExportQuestions.vfp
*Displays a message when the question has been exported and calls the createFile() action to create the 

Controllers and Extensions:
*Standard Controller to Exam_Question__c in order to place custom button on record-detail page 
*ExportQuestionsController extension 



## Flows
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

## Processes
### AssignExams
Description: This process is launched when an Exam_Result__c record is created or updated and automatically assigns exams to heroes.

Criteria:
* Exam Passed and Next Exam Ready - The Pass__c checkbox field on the Exam_Result__c object is set to true, the Status__c field is set to "Completed", and the Next_Exam__c field on the related Exam__c object exists (i.e. is not null).
* Exam Failed - The Pass__c checkbox field on the Exam_Result__c object is set to false and the Status__c field is set to "Completed".

Immediate Actions:
* New Exam Assignment - Create a new Exam_Result__c record with the Account__c field equal to that of the record that triggered the process and the Exam__c field equal to the Next_Exam__c field of the Exam__c record related to the Exam_Result__c record that triggered the process, and the Status__c field equal to "Assigned".
* Reassign Exam - Create a new Exam_Result__c record with the Account__c, Exam__c, Passing_Grade_Override__c, and Time_Limit_Override__c fields equal to that of the Exam_Result__c record that triggered the process, the Graded__c field set to false, and the Status__c field set to assigned.

## Apex Triggers
### ExamResultTrigger
Description: Trigger for the Exam_Result__c object. Fires on before insert and before update.

#### ExamResultTriggerHandler
Description: Handler class for the ExamResultTrigger trigger

Public Methods:
* PreventDuplicateExams - If an Exam_Result__c record that is being inserted or updated to have its Status__c field set to "Assigned", but a record corresponding to the same Exam__c record and same Account_c record already has its status set to "Assigned", set the status of the new record to "Unassigned".

<details/>