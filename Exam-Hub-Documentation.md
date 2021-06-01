# Exam Hub Component Documentation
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
* SubmitClick(): Submit button handler, submit the file, clear the text and send user back to first page of wizard. Then use helper to parse questions into objects that will be sent toward ApexController.
* SubmitQuestionList(): Takes the list of questions and titan and passes it to the Apex controller for parsing.

# Exam Hub Apex Class Documentation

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
# Exam Hub Flow Documentation

# Exam Hub Component Documentation
