
***

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 8 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> 
#### Exam Question Flag Package Component Dependency Chart
![](https://i.imgur.com/xSBThXk.png)

***
## [Lightning Web Component](https://github.com/revaturelabs/TrialoftheTitans/wiki/Question-Flag-Lightning-Web-Component) <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> Iteration 8 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" />

## [Apex Classes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Question-Flag-Apex-Classes)

## Flows
### Submit Question for Approval
Description: This is a record triggered flow that will submit all newly created questions for approval.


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
