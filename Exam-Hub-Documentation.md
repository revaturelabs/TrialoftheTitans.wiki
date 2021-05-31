# Exam Hub Component Documentation
### GIFT Import
Description: Used to import files in GIFT format to create exam questions in the database.

Attributes:
* initMessage (String) - A string containing the init message, updated when JS controller has finished receiving initial attribute values from Apex controller.

Private Methods:
* DoInit - Used to initialize the component with initial Picklist values using the helper.
* HandleUploadFile

Helper Methods:
* HandleInit - Retrieves initial picklist values from Apex controller.

# Exam Hub Apex Class Documentation

### AuraGIFTImportController
Description: This class is used in the GiftImport component. Imports GIFT-formatted file, sorts questions, creates Exam_Question__c

Public Methods:
* ImportFile(List<ExamQuestion> questionList, String titan): Takes in titan and questionList from Aura controller and passes them on to other methods for parsing. Returns the number of created and updated records.
* SortQuestions(List<ExamQuestion> examQuestionList): Sorts the questions taken in from the Aura component based on their types.
* CreateRecords(Map<String,List<ExamQuestion>> sortedQuestions, String titan): Upserts Exam_Question__c records from sorted exam questions.
* HandleInit(): Grabs list of titan and technology names and Ids and returns them to the GiftImport helper.

Private Methods:
None

- [x] Tests Written? 

Code Coverage: 100%