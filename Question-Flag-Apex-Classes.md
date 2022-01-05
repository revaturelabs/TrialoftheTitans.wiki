# Apex Classes

[Back to Question Flag](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Question-Flag-Documentation)

### QuestionFlagUpdates
Description: This class is used in tandem with the Exam_Question__c object.

Public Methods:
* lookupQuestion(Id questionId) - Takes in a question Id and checks to see whether or not the question was flagged.
* flagQuestion(Id questionId, String category, String subcategory, String notes) - Looks up a question and marks it as flagged.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 75%

Note:
* In order to achieve 100% testing, future iterations will have to: 
     1) Include a "negative" test that will make sure the catch block is operating as it's supposed too.
     2) Find a way to populate the custom fields "Flag_Category__c", "Flag_Subcategory__c", and "Flag_Notes__c".
* The first is pretty straight forward, but for the second since "Flag_Subcategory__c" picklist is dependent on "Flag_Category__c" there might be extra syntax that is necessary to populate the fields.