# Apex Classes

[Back to Exam Hub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Question-Flag-Documentation)

### QuestionFlagUpdates
Description: This class is used in tandem with the Exam_Question__c object.

Public Methods:
* lookupQuestion(Id questionId) - Takes in a question Id and checks to see whether or not the question was flagged.
* flagQuestion(Id questionId, String category, String subcategory, String notes) - Looks up a question and marks it as flagged.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 75%