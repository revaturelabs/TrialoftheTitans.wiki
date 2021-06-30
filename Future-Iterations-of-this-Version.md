# Future Iterations of Version 1

## ExamHub
- Add functionality for taking exams
- Add the ability to automatically mark hero answers right or wrong
- Add maximum retries for exams
- Add Exam edit table similar to pool and questions table

## Herohub

## Titan Page
- Progress bar to display Titan progress
- Dynamic styling to reflect user
- Include skills data/sub-skills to reflect skills more accurately
- Implement a more direct message style for the congratulatory message for titan conquests. 

# Future Iterations of Version 2

## Exam Interview Component

## Submission of the Exam
- On Submit of the Exam create the Hero_Answer_c objects for each question answered and also automatically create the Exam_Result_c object based on how the Hero did on the Exam. Currently the submit button just refreshes the page. 
## SOQL Query Enhancement
- When questions are pulled I want make the query pull based on the examID and a pool that is related to the Exam. Also pull a certain amount of question from that pool based on a field on the Exam_Pool_Assignment__c. Currently just pulls info from Exam_Questions__c.
