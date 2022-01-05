### Question Flag
[Back to Question Flag](https://github.com/revaturelabs/TrialoftheTitans/wiki/Exam-Question-Flag-Documentation)

Description: This component allows the user to flag a question for review.

Properties:
* `awaitState` - This is true whenever `recordId` hasn't been set yet. If true, the component cannot be interacted with yet.
* `categoryList` - A `@wire` method populates this with all possible categories for a flag. These are filled directly into the category dropdown.
* `errorMessage` - If an error occurs, this should be populated with a string containing the details of the error. This string should be displayed in the footer of the component.
* `flagInProgress` - Indicates that the user is in the process of flagging a question. This becomes true when the user clicks the flag button, then becomes false after the user clicks the submit button.
* `flagState` - This is true whenever the component has a `recordId` but the user hasn't clicked the flag button yet.
* `maxNotesLength` - The maximum number of characters that the user can enter in the notes text area.
* `noteState` - This becomes true after the user clicks the flag button. If true, the user should be able to see the category and subcategory dropdowns, as well as the notes text area.
* `objectInfo` - A `@wire` method populates this with information about the `Exam_Question__c` object. This is used for retrieving the `categoryList` and `subcategoryList` variables.
* `@api recordId` - The only public property. Automatically filled with the Id of whatever record page you are viewing... if this LWC is on a record page. If not, this should be manually set to the `Id` of the `Exam_Question__c` you wish to flag.
* `subcategoryList` - A `@wire` method populates this with all possible subcategories for a flag. These are **not** filled directly into the subcategory dropdown, but a subset of them are filled into it when the user selects a category.
* `submitted` - This is set to true after a flag is successfully submitted.
* `submittedState` - This becomes true after a flag is submitted for the component's `recordId`. If true, the user should see a message thanking them for their feedback.

Methods:
* `@wire categoryPicklistValuesRetrieved()` - The method that fills the `categoryList` variable.
* `@wire subcategoryPicklistValuesRetrieved()` - The method that fills the `categoryList` variable.
* `flagButtonClicked()` - Event response: The user clicked the flag button. This method makes the category, subcategory, and notes visible to the user so that they can edit them. It also calls the asynchronous method that looks up the Exam_Question__c by its Id and tries to populate the question accordingly.
* `async retrieveQuestionFlagState()` - Calls an Apex method to look up the Exam_Question__c by its Id and get its category, subcategory, and notes if they are already filled in.
* `unflagButtonClicked()` - Event response: The user clicked the Flag button a second time. This makes the category, subcategory, and notes invisible again.
* `categoryChanged()` - Event response: The user picked a category from the combo box. Populates the subcategory combo box with the appropriate options.
* `submitButtonClicked()` - Event response: The user clicked the Submit button. This makes the category, subcategory, and notes invisible again, and calls the asynchronous method that pushes the flag data to Salesforce.
* `async submitQuestionFlag()` - Calls an Apex method to update the category, subcategory, and notes, as well as mark the question as flagged. The question is **not** deactivated or removed from any question pools at this time.

Notes:
* Although this component should be code-complete and functional, it has **not** been tested yet due to time constraints.
* As a shortcut, this component can be added to the record page for Exam Questions.
* When this component is actually implemented, it will either need to be inside another component that can set its `recordId` property, or there will need to be some sort of custom event created. This is a job for a future iteration.
* Right now, the `maxNotesLength` is hard-coded to 500. In the future, this should be dynamically set to the maximum number of characters that the notes field can handle in Salesforce.