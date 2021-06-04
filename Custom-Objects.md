## Account
## API Name: Account
Dependant Package: Core
Required In: All

### Added Fields
| Label            | API Name        | Data Type           | In Package |
|------------------|-----------------|---------------------|------------|
| Curriculum	   | Curriculum__c   | Lookup(Currriculum) | Core       |
| Squad            | Squad__c	     | Lookup(Squad)	   | HeroHub    |
| Team		   | Team__c         | Lookup(Team)	   | Titan      |

### Record Types
| Label            | API Name        | In Package |
|------------------|-----------------|------------|
| Hero		   | Hero            | Core	  |

## Titan
### API Name: Titan__c

### Required Fields

| Label            | API Name        | Data Type         |
|------------------|-----------------|-------------------|
| Technology       | Technology__c   | Global Picklist   | 


### Optional Fields

| Label                  | API Name                  | Data Type                     |
|------------------------|---------------------------|-------------------------------|
| Curriculum             | Curriculum__c             | Lookup(Cirriculum)            |
| First Exam             | First_Exam__c             | Lookup(Exam)                  |
| Number of Skills       | Number_of_Skills__c       | Roll-Up Summary (COUNT Skill) |

## Curriculum
### API Name: Curriculum__c

Dependant Package: Core
Required In: Core

### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|

### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|


## Skill
### API Name: Skill__c

### Required Fields

| Label            | API Name            | Data Type       |
|------------------|---------------------|-----------------|
| Titan            | Titan__c            | Master-Detail   |
| Skill Breakdown  | Skill_Breakdown__c  | Text Area       |
| Skill Type       | Skill_Type__c       | Picklist        |
| Assignments      | Assignments__c      | Text            |

### Optional Fields

| Label                  | API Name                  | Data Type           |
|------------------------|---------------------------|---------------------|

## Exam
### API Name: Exam__c

Dependent Package: Exam
Required In: Exam, Titan

#### Required Fields

| Label            | API Name        | Data Type       |
|------------------|-----------------|-----------------|

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package		  |
|------------------------|---------------------------|---------------------|----------------------|
| Next Exam              | Next_Exam__c              | Lookup(Exam)        |    Exam              |
| Titan                  | Titan__c                  | Lookup(Titan)       |	Exam		  |
| Default Passing Grade  | Default_Passing_Grade__c  | Percent(3,0)        |	Exam		  |
| Default Time Limit     | Default_Time_Limit__c     | Number(18,0)        |	Exam	          |

## Exam Question
### API Name: Exam_Question__c

Dependent Package: Exam
Required In: Exam, Hero Hub

#### Required Fields

| Label            | API Name            | Data Type       |In Package            |
|------------------|---------------------|-----------------|----------------------|

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Skill                  | Skill__c                  | Lookup              | Exam                |
| Answer Explanation     | Answer_Explanation__c     | Text Area (Long)    | Exam                |
| Correct Answer(s)      | Correct_Answer_s__c       | Text Area (Long)    | Exam                |
| Missing Word?          | Missing_Word__c           | Checkbox            | Exam                |
| Options                | Options__c                | Text Area (Long)    | Exam                |
| Question Text          | Question_Text__c          | Text Area (Long)    | Exam                |
| Question Title         | Question_Title__c         | Text (80)           | Exam                |
| Question Type          | Question_Type__c          | Picklist            | Exam                |
| Technology             | Technology__c             | Formula             | Exam                |
| Titan                  | Titan__c                  | Lookup(Titan)       | Exam                |


## Exam Result
### API Name: Exam_Result__c

Dependent Package: Exam
Required In: Hero Hub, Exam, Titan Page

#### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|


#### Optional Fields

| Label                    | API Name                    | Data Type                           | In Package          |
|--------------------------|-----------------------------|-------------------------------------|---------------------|
| Account                  | Account__c                  | Lookup(Account)                     | Exam                |
| Exam                     | Exam__c                     | Lookup(Exam)                        | Exam                |
| Graded                   | Graded__c	 	         | Checkbox                            | Exam                |
| Pass                     | Pass__c	 	         | Formula(Checkbox)                   | Exam                |
| Passing Grade Override   | Passing_Grade_Override__c   | Percent(3,0)                        | Exam                |
| Score                    | Score__c	 	         | Formula(Percent)                    | Exam                |
| Show Answer Explanations | Show_Answer_Explanations__c | Checkbox                            | Exam                |
| Status                   | Status__c                   | Picklist                            | Exam                |
| Time Limit Override      | Time_Limit_Override__c      | Number(18,0)                        | Exam                |
| Total Answers            | Total_Answers__c            | Roll-Up Summary (COUNT Hero Answer) | Exam                |
| Toal Correct             | Total_Correct__c            | Roll-Up Summary (COUNT Hero Answer) | Exam                |


## Hero Answer
### API Name: Hero_Answer__c
 
Dependent Package: Exam
Required In: Exam, Hero Hub

#### Required Fields

| Label            | API Name        | Data Type       		   | In Package      |
|------------------|-----------------|-----------------------------|-----------------|
| Exam Question    | Exam_Question__c| Master_Detail(Exam Question)| Exam	     |
| Exam Result      | Exam_Result__c  | Master-Detail(Exam Result)  | Exam      	     |

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Correct                | Correct__c                | Checkbox            | Exam                |


## Exam Pool Assignment
### API Name: Exam_Pool_Assignment__c
 
Dependent Package: Exam
Required In: Exam, Hero Hub

#### Required Fields

| Label            | API Name        | Data Type       		   | In Package      |
|------------------|-----------------|-----------------------------|-----------------|
| Question Pool    | Question_Pool__c| Master_Detail(Exam Question)| Exam	     |
| Exam             | Exam__c         | Master-Detail(Exam Result)  | Exam      	     |

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Number To Pull         | Number_To_Pull__c         | Number              | Exam		 |


## Question Assignment
### API Name: Question_Assignment__c

Dependent Package: Exam
Required In: Exam

#### Required Fields

| Label            | API Name            | Data Type       | In Package      |
|------------------|---------------------|-----------------|-----------------|
| Exam Question    | Exam_Question__c    | Master-Detail   | Exam            |
| Question Pool    | Question_Pool__c    | Master-Detail   | Exam            |


#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| CompoundKey            | CompoundKey__c            | Text Area           | Exam                |


## Question Pool
### API Name: Question_Pool__c

Dependent Package: Exam
Required In: Exam

### Required Fields

| Label            | API Name            | Data Type       | In Package           |
|------------------|---------------------|-----------------|----------------------|


### Optional Fields

| Label                  | API Name                  | Data Type           |In Package            |
|------------------------|---------------------------|---------------------|----------------------|
| Number of Questions    | Number_Of_Questions__c    | Roll-up(COUNT)      |Exam                  |


## Cohort
### API Name: Cohort__c
 

### Required Fields

| Label            | API Name        | Data Type       |
|------------------|-----------------|-----------------|


### Optional Fields

| Label                  | API Name                  | Data Type           |
|------------------------|---------------------------|---------------------|
| Curriculum             | Curriculum__c             | Lookup(Curriculum)  |


## Squad
### API Name: Squad__c
 
### Required Fields

| Label            | API Name        | Data Type          |
|------------------|-----------------|--------------------|
| Team             | Team__c         | Master-Detail(Team)|

### Optional Fields

| Label                  | API Name                  | Data Type           |
|------------------------|---------------------------|---------------------|
| Score                  | Score__c                  | Number              |



## Team
### API Name: Team__c
 
### Required Fields

| Label            | API Name        | Data Type       |
|------------------|-----------------|-----------------|

### Optional Fields

| Label                  | API Name                  | Data Type                   |
|------------------------|---------------------------|-----------------------------|
| Primary Color          | Primary_Color__c          | Text                        |
| Secondary Color        | Secondary_Color__c        | Text                        |
| Slogan                 | Slogan__c                 | Text                        |
| In Lead?               | In_Lead__c                | Checkbox                    |
| Squad Sum              | Squad_Sum__c              | Roll-Up Summary (SUM Squad) |





