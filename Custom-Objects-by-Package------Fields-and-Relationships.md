# Custom Objects, Fields
### Alphabetical List of Custom Objects, Standard Objects with Custom Fields and Packages Where Used
_Core package refers to the Trial of the Titans Package_

***
## About Me Record (API Name: About_Me_Record__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| About Me Record Name| Name         | Text(255), required |Portfolio   |
| About Me         | About_Me__c     | Rich Text Area(32768)| Portfolio |
| User             | User__c         | Lookup(User)        | Portfolio  |


## Account (API Name: Account)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Account Name     | Name            | Text(255), required | |
| Active           | Active__c       | Picklist            | Core       |
| Cohort           | Cohort__c       | Lookup              | Core       |
| Curriculum	   | Curriculum__c   | Lookup              | Core       |
| Squad            | Squad__c	     | Lookup    	   | Core       |
| Team		   | Team__c         | Lookup    	   | Core       |
| Weekly Arete Number| Weekly_Arete_Number__c | Roll-Up Summary(SUM),Number(16,2) | HeroHub| 

_Child Relations_
| Child Relationship Name  |       Object          | Field         |
|--------------------      |-----------------      |---------------|
| Exam_Results__r          | Exam_Result__c        | Account__c	   |
| Hero_Assessments__r      | Hero_Assessment__c    | Hero__c       |
| Mock_Interview_Selves__r | Mock_Interview_Self__c| Account__c    |
| One_on_Ones__r	   | One_on_One__c         | Hero__c       |
| Project_Reviews__r       | Project_Review__c     | Account__c    |
| QC_Flags__r              | QC_Flag__c	           | Account__c    |
| QC_Interviews__r         | QC_Interview__c       | Account__c    |
| Weekly_Aretes__r         | Weekly_Arete__c	   |Weekly_Arete_Number__c|

_Record Types_
| Field Label      | API Name        | In Package | Description                   |
|------------------|-----------------|------------|-------------------------------|
| Hero		   | Hero            | Core	  | Record type for Hero Account  |

***

## Assessment (API Name: Assessment__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
|Assessments Name  |Name	     | Text(80)            |            |
|Assessment Type   |Type__c          | Picklist            | Core       |
|Description       |Description__c   | LongTextArea        | Core       |

_Child Relations_
| Relationship Name  |     Object       | Field               |
|--------------------|-----------------  |---------------------|
|Hero_Assessments__r | Hero_Assessment__c|	Assessment__c|

***
## Award (API Name: Award__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Award Name       | Name            | Text(255), required |Portfolio   |
| Date Received    | Date_Received__c| Date                |Portfolio   |
| User             | User__c         | Lookup(User)        |Portfolio   |
***

## Category (API Name: Category__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Category Name    | Name            | Text(255), required |Portfolio   |
| User             | User__c         | Lookup(User)        |Portfolio   |
***

## Certification (API Name: Certification__c)

| Field Label        | API Name             | Data Type              | In Package |
|--------------------|----------------------|------------------------|------------|
| Certification Name | Name	            | Text(80)               |            |
| Assessor           | Assessor__c          | Text(40)               |Core       |
| Candidate          | Candidate__c         | Master-Detail(Contact) |TitanHub    |
| Certification Exam | Certification_Exam__c| Master-Detail(Certification Exam) | TitanHub| 
| Date Issued        | Date_Issued__c       | Date                   |Core, TitanHub|
| Image URL          | Image_URL__c         | Text(140)              |Core, TitanHub|
| List Label         | List_Label__c        | Formula(Certification_Exam__r.Name & “--” & TEXT(Date_Issued__c)| Portfolio  |
| User               | User__c              | Lookup(User)           |Core, TitanHub|
| Verification Site  | Verification_Site__c | Text(60)               |Core, TitanHub|

***

## Certification Exam (API Name: Certification_Exam__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Certification Exam Name | Name     | Text(80)            | TitanHub   |


_Child Relations_
| Relationship Name  |  Object    | Field                    |
|--------------------|-----------------|---------------------|
| Certifications__r  | Certification__c| Certification_Exam__c |
| Exam_Topics__r     | Certification__c| Certification_Exam__c |

***

## **Coding Assessment (API Name: Coding_Assessment__c)**

| Field Label      | API Name         | Data Type       		                       | In Package|
|------------------|----------------- |----------------------------                            |-----------|
|Coding Assessment Name| Name         | ext(80),Auto Number,required                             |      |
|Titan             |Titan__c          |Lookup(Titan)                                             | Core |
| Percent Passed   | Percent_Passed__c|Formula,Percent(18,2)                                     | Core |
| Passed           | Passed__c        |Roll-Up Summary(COUNT Hero Apex Test Result),Number(18,0) | Core |
| Failed           | Failed__c        |Roll-Up Summary(COUNT Hero Apex Test Result),Number(18,0) | Core |

_Child Relationships_
| Relationship Name       | Object                  | Field               |
|--------------------     |-----------------        |---------------------|
|Hero_Apex_Test_Results__r|Hero_Apex_Test_Result__c |Coding_Assessment__c |

***

## **Cohort (API Name: Cohort__c)**

| Field Label              | API Name       | Data Type           |  In Package  |
|--------------------|----------------------|---------------------|--------------|
|Cohort Name         | Name                 | Text(80)            |              |
|Curriculum          | Curriculum__c        | Lookup(Curriculum)  |          Core|
|Currently Active    | Active__c            | Checkbox,default false|        Core|
| Average Score      | Average_Score__c     | Formula Number (16, 2) |       Core|
| QC Interview Count | QC_Interview_Count__c| Roll-up Summary,Number(18, 0)| Core|
| QC Interview Sum   | QC_Interview_Sum__c  | Roll-up Summary,Number(3,2)|   Core|

_Child Relations_
| Relationship Name  | Child Object    |          Field  |
|--------------------|-----------------|-----------------|
|Accounts__r         |	Account        |	Cohort__c|
|Cohort_Weeks__r     |	Cohort_Week__c |	Cohort__c|
|Project_Reviews__r  |	Project_Review__c|	Cohort__c|
|QC_Interviews__r    |	QC_Interview__c|	Cohort__c|

***

## **Cohort Week (API Name: Cohort_Week__c)**

| Field Label        | API Name              | Data Type           | In Package  |
|--------------------|-----------------------|---------------------|-------------|
| Cohort Week Name   | Name                  | Text(80)            ||
| Cohort             | Cohort__c             | Lookup(Cohort__c)   | Core, HeroHub|
| Winning Squad      | Winning_Squad__c      | Lookup(Squad__c)    | Core, HeroHub|

***

## **Contact (API Name: Contact)**

| Field Label        | API Name              | Data Type             | In Package  |
|--------------------|-----------------------|---------------------  |-------------|
| Languages          | Languages__c          | Text(100)             ||
| Level              | Level__c              | Picklist              ||
| Logged In          | Logged_In__c          | Checkbox,default false| HeroHub|
| Weekly News        | Weekly_News__c        | boolean, required     | HeroHub|

_Child Relations_
| Relationship Name  | Child Object    | Field        |
|--------------------|-----------------|--------------|
| Certifications__r  | Certification__c| Candidate__c |
| Project_Reviews__r |Project_Review__c| Contact__c  |

***

## **Curriculum (API Name: Curriculum__c)**

| Field Label              | API Name        | Data Type     | In Package |
|--------------------|-----------------------|---------------|------------|
|Curriculum Name     |Name                   |Text(80)       |-|
|Technology          |Technology__c          |Picklist       |  Core |

_Comment: Neither field of Curriculum is a required required field.

_Child Relations_
| Relationship Name | Child Object    | Field       |
|-------------------|-----------------|-------------|
|Accounts__r	    |Account	      |Curriculum__c|
|Cohorts__r	    |Cohort__c	      |Curriculum__c|
|Titans__r	    |Titan__c	      |Curriculum__c|

***
## Custom Skill (API Name: Custom_Skill__c)

| Field Label      | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Category         | Category__c     | Master-Detail(Category)|Portfolio   |
| Custom Skill Name| Name            | Text(255), required |Portfolio   |
| Progress         | Progress__c     | Number(18,0)        |Portfolio   |
| Skill Number     | Skill_Number__c | Autonumber          |Portfolio   |
| User             | User__c         | Lookup(User)        |Portfolio   |
***

## Education (API Name: Education__c)

| Field Label      | API Name        | Data Type         | In Package |
|------------------|-----------------|-------------------|------------|
| Education Name   | Name            | Text(80)          | |
| DateGraduate     | DateGraduate__c | Date              |Core |
| Degree           | Degree__c       | Text(40)          |Core |
| Gpa              | Gpa__c          | Number(4,2)       |Core |
| Image URL        | Image_URL__c    | Text(200)         |Core |
| Major            | Major__c        | Text(40)          |Core |
| Portfolio Status | Portfolio_Status__c| Picklist       |Core, HeroHub|
| User             | User__c         | Lookup(User)      |Core |

***

## Equivalency (API Name: Equivalency__c)
_Dependent Package: Trainer_
_Required In: Trainer_

| Field Label      | API Name        | Data Type         | In Package |
|------------------|-----------------|-------------------|------------|
| Equivalency      | Name            | Text(80)          |  |
| Project          | Project__c      | Lookup(Project)   | Core |
| Skill            | Skill__c        | Lookup(Skill)     | Core |
| Skill Equivalency| Skill_Equivalency__c | Number(3,0)  | Core | 
| User             | User__c         | Lookup            | Core |

***

## **Exam (API Name: Exam__c)**

| Field Label            | API Name                  | Data Type         | In Package  |
|------------------------|---------------------------|-------------------|-------------|
| Exam Name              | Name                      | Text(80)          |-|
| Next Exam              | Next_Exam__c              | Lookup(Exam)      | Core |
| Titan                  | Titan__c                  | Lookup(Titan)     | Core |
| Default Passing Grade  | Default_Passing_Grade__c  | Percent(3,0)      | Core |
| Default Time Limit     | Default_Time_Limit__c     | Number(18,0)      | Core |


_Child Relations_
| Relationship Name  |  Object                  | Field       |
|--------------------|-----------------         |-------------|
|Exam_Pools__r       |	Exam_Pool_Assignment__c	|Exam__c      |
|Exam_Results__r     |	Exam_Result__c	        |Exam__c      |
|Next_Exam__r        |	Exam__c                 |Next_Exam__c |
|Titans__r	     |  Titan__c                |First_Exam__c|

***

## Exam Pool Assignment (API Name: Exam_Pool_Assignment__c)

| Field Label      | API Name        | Data Type                   | In Package      |
|------------------|-----------------|-----------------------------|-----------------|
| Name             |Exam Pool Assignment Name |Text(80),AutoNumber,required|  -|
| Question Pool    |Question_Pool__c | Master_Detail(Exam Question)| Core    |
| Exam             |Exam__c          | Master-Detail(Exam Result)  | Core    |
| Number To Pull   |Number_To_Pull__c| Number(18, 0)               | Core    |

***

## Exam Question (API Name: Exam_Question__c)

| Field Label            | API Name                  | Data Type           | In Package    |
|------------------------|---------------------------|---------------------|---------------|
| Question Title         | Name                      | Text(80)            | -             |
| Skill                  | Skill__c                  | Lookup(Skill)       | Core          |
| Answer Explanation     | Answer_Explanation__c     | LongTextArea        | Core          |
| Correct Answer(s)      | Correct_Answer_s__c       | LongTextArea        | Core          |
| Missing Word?          | Missing_Word__c           | Checkbox,default false| Core        |
| Options                | Options__c                | LongTextArea        | Core          |
| Question Text          | Question_Text__c          | LongTextArea        | Core          |
| Question Type          | Question_Type__c          | Picklist            | Core          |  
| Technology             | Technology__c             | Formula, Text(1300) | Core          |
| Titan                  | Titan__c                  | Lookup(Titan)       | Core          |
| Explanation            | Flag_Notes__c             | Lookup(Titan)       | Core          |
| Flag Categories        | Flag_Category__c          | Picklist            | Core          |
| Flag Notes             | Flag_Notes__c             | Text Area(255)      | Core          |
| Flag Sub-Categories    | Flag_Subcategory__c       | Picklist            | Core          |
| IsActive               | IsActive__c               | Checkbox            | Core          |
| isFlagged              | isFlagged__c              | Checkbox            | Core          |

_Comments:_
1. Question Type is not a required field and has no set default value. It should be a required field.
2. Missing Word?  is a required field, unchecked by default. It is listed as an inactive option of the Question Type picklist. This might just be a misplaced field. It could mean "fill-in-the-blank" question type.

_Child Relations_
| Relationship Name      |  Object                | Field               |
|--------------------    |------------------------|---------------------|
|Hero_Answers__r         | Hero_Answer__c         |Exam_Question__c     |
|Question_Assignments__r | Question_Assignment__c |Exam_Question__c     |

***

## Exam Result (API Name: Exam_Result__c)

| Field Label              | API Name                    | Data Type                           | In Package  |
|--------------------------|-----------------------------|-------------------------------------|-------------|
| Exam Result Number       | Name                        | Text(80),Auto Number,required       |             |
| Account                  | Account__c                  | Lookup(Account)                     | Core        |
| Exam                     | Exam__c                     | Lookup(Exam)                        | Core        |
| Graded                   | Graded__c	 	         | Checkbox,default false              | Core        |
| Pass                     | Pass__c	 	         | Checkbox,formula                    | Core        |
| Passing Grade Override   | Passing_Grade_Override__c   | Percent(3,0)                        | Core        |
| Score                    | Score__c	 	         | Formula, Percent(18,2)              | Core        |
| Show Answer Explanations | Show_Answer_Explanations__c | Checkbox,default false              | Core        |
| Status                   | Status__c                   | Picklist                            | Core        |
| Time Limit Override      | Time_Limit_Override__c      | Number(18,0)                        | Core        |
| Total Answers            | Total_Answers__c            | Roll-Up Summary(COUNT Hero Answer),Number(18,0) | Core |
| Total Correct            | Total_Correct__c            | Roll-Up Summary(COUNT Hero Answer),Number(18,0) | Core |

_Child Relations_
| Relationship Name  | Child Object    | Field               |
|--------------------|-----------------|---------------------|
| Hero_Answers__r    |	Hero_Answer__c | Exam_Result__c      |

***

## Exam Topic (API Name: Exam_Topic__c)

| Field Label      | API Name             | Data Type         |                     In Package |
|------------------|-----------------     |-------------------|--------------------------------|
| Exam Topic Name  | Name                 | Text(80)          |                                |
|Certification Exam| Certification_Exam__c| Master-Detail(Certification_Exam__c)|      TitanHub|
| Weight           | Weight__c       |      Percent(3,0)      |                        TitanHub|

_Child Relations_
| Relationship Name  |      Object     | Field               |
|--------------------|-----------------|---------------------|
| Titan_Topics__r    | Titan_Topic__c  | Exam_Topic__c       |

***

## Experience (API Name: Experience__c)

| Field Label      | API Name        | Data Type         | In Package |
|------------------|-----------------|-------------------|-------------------|
| Experience Name  | Name            | Text(80)          ||
| Company          | Company__c      | Text45),required  |Core|
| End Date         | End_Date__c     | Date,required     |Core|
| Position         | Position__c     | Text(30),required |Core|
| Start Date       | Start_Date__c   | Date,required     |Core|
| User             | User__c         | Lookup(User)      |Core|

***

## Feedback (API Name: Feedback__c)

| Field Label      | API Name        | Data Type                  | In Package |
|------------------|-----------------|------------------          |------------|
| ID               | Name            | Text(80),Auto Number,required |  |
| Body Language    | Body_Language__c| Number(1, 0)               |  Core   |
| Comments         | Comments__c     | TextArea(255)              |  Core   |
| Confidence       | Confidence__c   | Number(1, 0)               |  Core   |
| Eye Contact      | Eye_Contact__c  | Number(1, 0)               |  Core   |
| Fluency          | Fluence__c      |Number(1,0),required        |  Core   |
| Fluency          | Fluency__c      | Number(1,0)                |  Core   |
| Mock Interview Self|Mock_Interview_Self__c|Master-Detail(Mock_Interview_Self__c)|  Core   |
| Type             | Type__c         |Picklist                    |  Core   |

_Comment: Fluency labels two different fields - one is required; something to address._

***

## Hero Answer (API Name: Hero_Answer__c)

| Field Label      | API Name        | Data Type       	           | In Package|
|------------------|-----------------|-----------------------------|-----------|
| Name	           |Hero Answer Number|Text(80)AutoNumber required |           |
| Answer Choice    |Answer_Choice__c  |LongTextArea                | Core      |
| Correct          | Correct__c      | Checkbox,default false      | Core      |
| Exam Question    | Exam_Question__c| Master-Detail(Exam Question)| Core      |
| Exam Result      | Exam_Result__c  | Master-Detail(Exam Result)  | Core      |  

***

## **Hero Apex Test Result (API Name: Hero_Apex_Test_Result__c)**

| Field Label              | API Name            | Data Type       		 | In Package |
|------------------        |-------------------  |-------------------------------|------------|
|Hero Apex Test Result Name| Name                |Text(80),AutoNumber,required   |            |
|Coding Assessment         | Coding_Assessment__c|Master-Detail(Coding Assessment)|Core       |
|Method Name               | Method_Name__c      | Text(100)                     | Core       |
|Passed                    | Passed__c           | Checkbox,default false        | Core       |

***

## Hero Assessment (API Name: Hero_Assessment__c)

| Field Label            | API Name        | Data Type       	         |In Package|
|------------------      |-----------------|-----------------------------|----------|
| Hero Assessment Name   | Name            | Text(80),AutoNumber,required|          |
| Assessment             | Assessment__c   | Master-Detail(Assessment)   | Core     |
| Hero                   | Hero__c         | Master-Detail(Hero)         | Core     |
| Notes                  | Notes__c        | Html                        | Core     |
| Overall Score          | Overall_Score__c| Percent(3,2)                | Core     |

***

## Job (API Name: Job__c)
| Field Label      | API Name        | Data Type         | In Package |
|------------------|-----------------|-------------------|------------|
| Job Name         | Name            | Text(80)          | Core |
| User             | User__c         | Text(18)required  | Core |      

_Comment:_
_Job is a floating object. It has no children or parents other than the User object through system fields. Its purpose and functionality needs to be addressed._

***

## MI Question Pool (API Name: MI_Question_Pool__c)

| Field Label      | API Name            | Data Type         | In Package  |
|------------------|---------------------|-------------------|-------------|
| ID               | Name                | Text(80),AutoNumber,required |             
| Question         | Question__c         | Text(255)         | Core     |
| Suggested Answer | Suggested_Answer__c | TextArea          | Core|
| Type             | Type__c             | Picklist          | Core|

_Child Relations_
| Relationship Name         |    Object              | Field  |
|---------------------------|------------------------|---------------------| 
| Mock_Interview_Selves__r  | Mock_Interview_Self__c | MI_Question_Pool_Soft_Skill__c |
| Mock_Interview_Selves1__r | Mock_Interview_Self__c | MI_Question_Pool_Tech_Skill__c |
| Mock_Interview_Selves2__r | Mock_Interview_Self__c | MI_Question_Pool_Other__c |
| Mock_Interview_Selves3__r | Mock_Interview_Self__c | MI_Question_Pool__c |

***

## Mock Interview Self (API Name: Mock_Interview_Self__c)

| Field Label             | API Name                     | Data Type                    | In Package |
|-------------------------|------------------------------|------------------------------|------------|
| ID                      | Name                         | Text(80),AutoNumber,required |            |
| AccountName             | AccountName__c               | Formula, Text                | Core       |
| Account                 | Account__c                   | Lookup(Account)              | Core       |
| Cohort                  | Cohort__c                    | Formula, Text                | Core       |
| MI Question Pool        | MI_Question_Pool__c          | Lookup(MI Question Pool)     | Core       |
| MI Question Pool Other  | MI_Question_Pool_Other__c    | Lookup(MI Question Pool)     | Core       |
| MI Question Pool Soft Skill |MI_Question_Pool_Soft_Skill |Lookup(MI Question Pool     | Core       |
| MI Question Pool Tech Skill |MI_Question_Pool_Tech_Skill |Lookup(MI Question Pool)    | Core       |
| Public                  | Public__c                    | Checkbox,default false       | Core       |
| Video                   | Video__c                     | Html                         | Core       |

_Child Relations_
| Relationship Name  |      Object          | Field               |
|--------------------|----------------------|---------------------| 
| Feedbacks__r       | Feedback__c          | Mock_Interview_Self__c |

***

## One on One (API Name: One_on_One__c)

| Field Label      | API Name              | Data Type            | In Package |
|------------------|-----------------      |-------------------   |------------|
| One on One Name  | Name                  | Text(80)             ||
| Hero             | Hero__c               | Master-Detail(Account)|   Core |
| Internal Comments| Internal_Comments__c  | LongTextArea         |    Core |
| Personal Comments| Personal_Comments__c  | LongTextArea         |    Core |
| Professionalism  | Professionalism__c    | Number(2,0),required |    Core |
| Skill Average    | Skill_Average__c      | Formula,Number(17, 1) |Core |
| Soft Skill Confidence| Soft_Skill_Confidence__c| Number(2,0),required|Core|
| Soft Skill Fluency| Soft_Skill_Fluency__c| Number(2,0),required |    Core |
| Technical Accuracy| Technical_Accuracy__c| Number(2,0),required |    Core |
| Technical Fluency | Technical_Fluency__c | Number(2,0),required |    Core |
| Trainer           | Trainer__c           | Lookup(User)         |    Core |
| Week              | Week__c              | Picklist,required    |    Core |

***

## Project (API Name: Project__c)

| Field Label               | API Name                 | Data Type         | In Package |
|---------------------------|--------------------------|-------------------|------------|
| Project Name              | Name                     | Text(80)          | |
| Description               | Description__c           | Html              | Core |
| Roles and Responsibilities| Roles_Responsibilities__c| Html              | Core |
| Technologies              | Technologies__c          | Html              | Core |
| User                      | User__c                  | Lookup(User__c)   | Core |

_Child Relations_
| Relationship Name  |       Object           | Field      |
|--------------------|------------------------|------------| 
| Equivalencies__r   | Equivalency__c         | Project__c |
| Project_Reviews__r | Project_Review__c      | Project__c |

***

## Project Review (API Name: Project_Review__c)

| Field Label      | API Name        | Data Type         | In Package |
|------------------|-----------------|-------------------|------------|
| Account          | Account__c      | Lookup(Account)   | Core |
| Cohort           | Cohort__c       | Lookup(Cohort)    | Core |
| Contact          | Contact__c      | Lookup(Contact)   | Core | 
| Project          | Project__c      | Lookup(Project)   | Core |

***

## **QC Flag (API Name: QC_Flag__c)**

| Field Label      | API Name        | Data Type       	     | In Package    |
|------------------|-----------------|-----------------------|---------------|
| QC Flag Name     | Name            | Text(80)              |               |
| Account          | Account__c      | Lookup(Account)       | Core          |
| Description      | Description__c  | LongTextArea          | Core          |
| QC Interview     | QC_Interview__c | Lookup(QC Interview)  | Core          |
| Type             | Type__c         | Picklist              | Core          |

***

## QC Interview (API Name: QC_Interview__c)

| Field Label      | API Name        | Data Type       		   | In Package      |
|------------------|-----------------|-----------------------------|-----------------|
| QC Name          | Name            | Text(80)                    |                 |
| Account          | Account__c      | Lookup (Account)            | Core            |
| Cohort           | Cohort__c       | Master-Detail (Cohort)      | Core            |
| Finalized        | Finalized__c    | Checkbox, required          | Core            |
| QC Score         | QC_Score__c     | Number(3,2)                 | Core            |
| Week             | Week__c         | Picklist                    | Core            |

_Child Relations_
| Relationship Name     |     Object         | Field               |
|-----------------------|--------------------|---------------------|      
| QC_Flags__r	        | QC_Flag__c           |QC_Interview__c    |
| QC_Question_Answers__r|QC_Question_Answer__c |QC_Interview__c    |

***

## QC Question (API Name: QC_Question__c)

| Field Label            | API Name            | Data Type       	   | In Package      |
|------------------------|-----------------    |-------------------------- |-----------------|
| QC Question Name       |Name                 | Text(80)                  ||
| Expected Answer        | Expected_Answer__c  | LongTextArea              | Core |
| QC Question Deck       | QC_Question_Deck__c | Lookup(QC Question Deck)  | Core |
| Question Body          | Question_Body__c    | TextArea(255)required     | Core |

***

## QC Question Answer (API Name: QC_Question_Answer__c)

| Field Label            | API Name        | Data Type       		   | In Package|
|------------------------|-----------------|-----------------------------  |-----------|
| QC Question Answer Name| Name            | Text(80),AutoNumber,required  |           |
| Score                  | Score__c        | Number(3,2),required          | Core |
| Expected Answer        |Expected_Answer__c|LongTextArea                  | Core |
| Hero Answer            | Hero_Answer__c  | LongTextArea                  | Core |
| QC Interview           | QC_Interview__c | Master-Detail (QC Interview)  | Core |
| Question               | Question__c     | TextArea(255)                 | Core |

***

## QC Question Deck (API Name: QC_Question_Deck__c)

| Field Label        | API Name              | Data Type       |In Package |
|--------------------|-----------------      |---------------- |-----------|
| Name               | QC Question Deck Name | Text(80)        |      |
| Week               | Week__c               | Picklist        | Core |

_Child Relationships_
| Relationship Name  | Child Object    | Field               |
|--------------------|-----------------|---------------------| 
|QC_Questions__r     |	QC_Question__c |QC_Question_Deck__c  |

***

## Question Assignment (API Name: Question_Assignment__c)

| Field Label      | API Name            | Data Type                    | In Package  |
|------------------|---------------------|-----------------             |-------------|
| Question Assignment Name| Name         | Text(80),AutoNumber,required ||  
| CompoundKey      | CompoundKey__c      | TextArea(255)                | Core |         
| Exam Question    | Exam_Question__c    | Master-Detail(Exam Question) | Core |
| Question Pool    | Question_Pool__c    | Master-Detail(Question Pool) | Core |

***

## Question Flow Helper (API Name: Question_Flow_Helper__c)

| Field Label            | API Name        | Data Type      | Package|
|------------------------|-----------------|--------------- |--------|
| Flow Helper Name       | Name            | Text(80)       |        |
| Option                 | Option__c       | Text(255)      | Core   |

_Comment:_ 
Question Flow Helper is a floating object. It has no parent or child other than the User object through system fields.
Its purpose and functionality needs to be addressed.

***

## Question Pool (API Name: Question_Pool__c)

| Field Label            | API Name                  | Data Type             |In Package |
|------------------------|---------------------------|-----------------------|-----------|
| Question Pool Name     | Name                      | Text(80)              ||
| Number of Questions    | Number_Of_Questions__c    | Roll-up Summary(COUNT)|Core     |

_Child Relations_
| Relationship Name      |       Object             | Field               |
|--------------------    |-----------------------  -|---------------------| 
|Exam_Pools__r           |Exam_Pool_Assignment__c   |Question_Pool__c     |
|Question_Assignments__r | Question_Assignment__c | Question_Pool__c     |

***

## Skill (API Name: Skill__c)

| Field Label      | API Name            | Data Type                    | In Package |
|------------------|---------------------|-----------------             |------------|
| Skill Name       | Name                | Text(80)                     | | 
| Assignments      | Assignments__c      | Text(255),required           | Core | 
| Skill Breakdown  | Skill_Breakdown__c  | TextArea(255),required       | Core | 
| Skill Type       | Skill_Type__c       | Multi-picklist(4,0),required | Core | 
| Titan            | Titan__c            | Master-Detail(Titan)         | Core |

_Child Relations_
| Relationship Name      |       Object                | Field               |
|--------------------    |------------------------     |---------------------| 
|Equivalencies__r        | Equivalency__c	       | Skill__c            |
|Question_Assignments__r | Question_Assignment__c      | Question_Pool__c|
|Exam_Questions__r       | Exam_Question__c	       | Skill__c            |

***

## Squad (API Name: Squad__c)
 
| Field Label      | API Name     | Data Type          | In Package |
|------------------|--------------|-----------------   |------------|
| Squad Name       | Name         | Text(80)           |  |
| Team             | Team__c      | Master-Detail(Team)| Core          |
| Score            | Score__c     | Number(18,0)       | Core, HeroHub |

***

## Team (API Name: Team__c)
 
| Field Label      | API Name          | Data Type            | In Package |
|------------------|------------------ |----------------------|------------|
|Team Name         | Name              | Text(80)             |      |
|In Lead?          | In_Lead__c        | Checkbox             | Core |
| Primary Color    | Primary_Color__c  | Text(7)              | Core |
| Secondary Color  | Secondary_Color__c| Text(7)              | Core |
| Slogan           | Slogan__c         | Text(50)             | Core |
| Squad Sum        | Squad_Sum__c      | Roll-Up Summary(SUM Squad)Number(18,0) | Core |

_Child Relations_
| Relationship Name  | Child Object           | Field               |
|--------------------|------------------------|---------------------| 
| Squads__r          | Squad__c               | Team__c             |

***

## Titan (API Name: Titan__c)            

| Field Label      | API Name        | Data Type                                      | In Package |
|------------------|-----------------|-------------------                            |-------------|
| Titan Name       | Name            | Text(80)                                      ||
| Curriculum       | Curriculum__c   | Lookup(Curriculum)                            | Core |
| First Exam       | First_Exam__c   | Lookup(Exam)                                  | Core | 
| Number of Skills | Number_of_Skills__c | Roll-Up Summary(COUNT Skill),Number(18,0) | Core |
| Required Titan | Required_Titan__c | Lookup(Titan)                                 | Core, HeroHub|
| Technology       | Technology__c   | Picklist,required                             | Core ||

_Child Relations_
| Relationship Name      |    Object             | Field            |
|--------------------    |---------------------- |------------------| 
| Coding_Assessments__r  | Coding_Assessment__c  | Titan__c         |
| Exam_Questions__r      | Exam_Question__c      | Titan__c         |
| Exams__r               | Exam__c               | Titan__c         |
| Skills__r              | Skill__c              | Titan__c         |
| Titan_Topics__r        | Titan_Topic__c        | Titan__c         |

***

## Titan Topic (API Name: Titan_Topic__c)
| Field Label      | API Name        | Data Type                     | In Package |
|------------------|-----------------|-------------------------------|------------|
| Titan Topic Name | Name            | Text(80) Auto Number,required |            |
| Exam Topic       | Exam_Topic__c   | Master-Detail(Exam_Topic__c)  |   TitanHub |
| Titan            | Titan__c        | Master-Detail(Titan__c)       |   TitanHub |

***

## User (API Name: User)

_Child Relations_
| Relationship Name  |       Object           | Field   |
|--------------------|------------------------|---------| 
| Certifications__r  | Certification__c       | User__c |
| Educations__r      | Education__c           | User__c |
| Equivalencies__r   | Equivalency__c         | User__c |
| Experiences__r     | Experience__c          | User__c |
| One_on_Ones__r     | One_on_One__c          | Trainer__c |
| Projects__r        | Project__c             | User__c |

_Note: All other relationships that User has are through system-generated fields._ 

***

## Video (API Name: Video__c)
| Field Label         | API Name              | Data Type                | In Package |
|------------------   |---------------------- | -------------------------|------------|
| Video Title         | Name                  | Text(80)                 |            |
| Difficulty          | Difficulty__c         | Picklist,required        | TitanHub|
| IsCurrentVideo      | IsCurrentVideo__c     | Checkbox,default false   | TitanHub|
| YoutubeThumbnailLink| YoutubeThumbnailLink__c| Url,required            | TitanHub|
| YoutubeVideoLink    | YoutubeVideoLink__c   | Url,required             | TitanHub|

***

## Weekly Arete (API Name: Weekly_Arete__c)

| Field Label      | API Name        | Data Type               | In Package   |
|------------------|-----------------|-------------------------|--------------|
| Arete            | Name            | Text(80)                |              |
| Active Week      | Active_Week__c  | Checkbox,default true   |       HeroHub|
| Arete Amount     | Arete_Amount__c | Number(16, 2)           |       HeroHub|
| Weekly Arete Number| Weekly_Arete_Number__c| Master-Detail(Account)| HeroHub|

***
















