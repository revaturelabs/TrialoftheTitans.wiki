# Objects<br/>
## Object: Mock_Interview_Self__c<br/>
Description: storing  data for each mock interview that user-created<br/>
Fields:
1. Account__c: lookup field for Account to indicate the user who is referenced
2. MI_Question_Pool_Soft_Skill__c: a lookup field for the question with soft skill type
3. MI_Question_Pool_Tech_Skill__c: a lookup field for the question with technical skill type
4. MI_Question_Pool_Other__c: a lookup field for the question with other type
5. Public__c: checkbox to indicate that the video is public for other people to see
<br/>

## Object: MI_Question_Pool__c<br/>
Description: store data for all question that will be used for the mock interview, need to create at least one for each type to run the application<br/>
Fields:
1. Type: the type of the current question record
2. Question: the actual question
3. Suggested_Answer__c: some notes to help the viewer to judge and give feedback for the answer in the mock interview
<br/>

## Object: Feedback__c<br/>
Description: store data for the feedback of the public mock interviews<br/>
Fields:
1. Mock_Interview_Self__c: a lookup field to link the current feedback to a mock interview
2. Body_Language__c: give the score for the performance of the current mock interview from 1-5
3. Confidence__c: give the score for the performance of the current mock interview from 1-5
4. Eye_Contact__c: give the score for the performance of the current mock interview from 1-5
5. Fluency__c: give the score for the performance of the current mock interview from 1-5
6. Comments__c: additional comment for the interview
7. Type__c: decide who is making this feedback
<br/>

# Aura Components:<br/>
### interviewQuestionComponent<br/>
Description: displaying the question information on the selfInterviewComponent<br/>

### selfInterviewComponent:<br/>
Description: handling the process of creating the Mock_Interview_Self__c record, uploading the video and linked it to the record, and doing self feedback (create a Feedback__c record) <br/>
by interacting with interviewQuestionClass controller

**Classes:**<br/>
interviewQuestionClass: controller for selfInterviewComponent<br/>****

<hr>

### MockInterviewVideoDisplay<br/>
Description: This component displays the associated video to a mock interview<br/>

### videoUploaderComponent<br/>
Description: This component adds an upload file feature, which uploads a file to the standard Files object<br/>

**Classes:**<br/>
MockInterviewData: a controller for the MockInterviewVideoDisplay component that gets the associated data to display a video<br/>

<hr>

### publicVideos<br/>
Description: This is the main component for the Hero hub Mock Interviews Feedback section. It contains the filter menu as well as the card that holds each mock interview record (the singleVideo component). This component uses the PublicVideosAuraController apex controller.<br/>

### singleVideo<br/>
Description: This is also only for the Hero hub. It contains a lightning:recordForm which creates a record on the Feedback__c object when submitted. It also contains the MockInterviewVideoDisplay component to show mock interviews that have been uploaded and made public.<br/>

### OraclePublicVideos<br/>
Description: This is the main component for the Oracle hub Mock Interviews Feedback tab. It contains the filter menu as well as the card that holds each mock interview record (the OracleSingleVideo component). This component uses the PublicVideosAuraController apex controller.<br/>

### OracleSingleVideo<br/>
Description: This is the one for the Oracle hub. It contains a lightning:recordForm which creates a record on the Feedback__c object when submitted. It also contains the MockInterviewVideoDisplay component to show Hero mock interviews that have been uploaded and made public.<br/>

**Classes:**<br/>
PublicVideosAuraController: controller for the PublicVideos and OraclePublicVideos components<br/>

<hr>