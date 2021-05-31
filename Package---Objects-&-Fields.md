Package Definitions for Objects and Fields
## Cohort
### API Name: Cohort__c

Dependant Package: Core
Required In: Core

### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|

### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Curriculum             | Curriculum__c             | Lookup(Curriculum)  | Core                |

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
| Technology             | Technology__c             | Global Picklist     | Core                |


## Exam
### API Name: Exam__c

Dependant Package: Exam
Required In: Exam, Titan

#### Required Fields

| Label            | API Name        | Data Type       |
|------------------|-----------------|-----------------|

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package		  |
|------------------------|---------------------------|---------------------|----------------------|
| Label                  | API Name                  | Data Type           |	Exam		  |
| Titan                  | Titan__c                  | Lookup              |	Exam		  |
| Default Passing Grade  | Default_Passing_Grade__c  | Percent(3,0)        |	Exam		  |
| Default Time Limit     | Default_Time_Limit__c     | Number(18,0)        |	Exam		  |


## Exam Question
### API Name: Exam_Question__c

Dependant Package: Exam
Required In: Exam, Hero Hub

#### Required Fields

| Label            | API Name            | Data Type       |In Package            |
|------------------|---------------------|-----------------|----------------------|

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Skill                  | Skill__c                  | Lookup              | Exam                |
| Answer Explanation     | Answer_Explanation__c     | Text Area (Long)    | Exam                |
| Correct Answer(s)      | Correct_Answer_s__c       | Text(255)           | Exam                |
| Missing Word?          | Missing_Word__c           | Checkbox            | Exam                |
| Options                | Options__c                | Text(255)           | Exam                |
| Question Text          | Question_Text__c          | Text Area (Long)    | Exam                |
| Question Title         | Name                      | Text                | Exam                |
| Question Type          | Question_Type__c          | Picklist            | Exam                |


## Exam Result
### API Name: Exam_Result__c

Dependant Package: Exam
Required In: Hero Hub, Exam, Titan Page

#### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|


#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Account                | Account__c                | Lookup(Account)     | Exam                |
| Exam                   | Exam__c                   | Lookup(Exam)        | Exam                |
| Graded                 | Graded__c	 	     | Checkbox            | Exam                |
| Passing Grade Override | Passing_Grade_Override__c | Percent(3,0)        | Exam                |
| Show Answer Explanations | Show_Answer_Explanations__c | Checkbox        | Exam                |
| Status                 | Status__c                 | Picklist            | Exam                |
| Time Limit Override    | Time_Limit_Override__c    | Number(18,0)        | Exam                |


## Hero Answer
### API Name: Hero_Answer__c
 
Dependant Package: Exam
Required In: Exam, Hero Hub

#### Required Fields

| Label            | API Name        | Data Type       		   | In Package      |
|------------------|-----------------|-----------------------------|-----------------|
| Exam Question    | Exam_Question__c| Master_Detail(Exam Question)| Exam	     |
| Exam Result      | Exam_Result__c  | Master-Detail(Exam Result)  | Exam      	     |

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|


## Question Assignment
### API Name: Question_Assignment__c

Dependant Package: Exam
Required In: Exam

#### Required Fields

| Label            | API Name            | Data Type       | In Package      |
|------------------|---------------------|-----------------|-----------------|
| Exam Question    | Exam_Question__c    | Master-Detail   | Exam            |
| Question Pool    | Question_Pool__c    | Master-Detail   | Exam            |


#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|


## Question Pool
### API Name: Question_Pool__c

Dependant Package: Exam
Required In: Exam

#### Required Fields

| Label            | API Name            | Data Type       | In Package           |
|------------------|---------------------|-----------------|----------------------|
| Question Pool    |Question_Pool_Exam__c| Master-Detail   |	Exam		  |

#### Optional Fields

| Label                  | API Name                  | Data Type           |In Package            |
|------------------------|---------------------------|---------------------|----------------------|
| Questions to Pull      | Qeustions_to_Pull__c      |       Number        |	Exam		  |


## Skill
### API Name: Skill__c

Dependant Package: Core
Required In: Hero Hub, Exam, Titan Page

### Required Fields

| Label            | API Name           | Data Type       | In Package      |
|------------------|--------------------|-----------------|-----------------|
| Titan            | Titan__c           | Master-Detail   | Core            |
| Skill Name	   | Skill_Name__c	| Text		  | Core            |
| Skill Breakdown  | Skill_Breakdown__C | Text area    	  | Core            |
| Assignments      | Assignments__C  	| Text            | Core            |
| Skill Type       | Skill_Type__c   	| multiselect PL  | Core            |
| Status	   | Status__c		| picklist	  | Core            |

#### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| 	
 
## Squad
### API Name: Squad__c

Dependant Package: Hero Hub
Required In: Hero Hub

### Required Fields

| Label            | API Name        | Data Type          | In Package      |
|------------------|-----------------|--------------------|-----------------|
| Team             | Team__c         | Master-Detail(Team)| Hero Hub        |
| Squad Name       | Name            | Text               | Hero Hub        |

### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|


### Read-Only Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Score                  | Score__c                  | Number              | Hero Hub            |


## Team
### API Name: Team__c
 
Dependant Package: Titan Page
Required In: Hero Hub, Titan Page

### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|
| Primary Color    | Primary_Color__c| Text Field      | Hero Hub        |
| Slogan           | Slogan__c       | Text Field      | Hero Hub        |

### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Secondary Color        | Secondary_Color__c        | Text Field          | Hero Hub            |


### Read-Only Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| In Lead?               | In_Lead__c                | Checkbox            | Hero Hub            |
| Squad Sum              | Squad_Sum__c              | Rollup Summary      | Hero Hub            |


## Titan
### API Name: Titan__c

Dependant Package: Core
Required In: Hero Hub, Exam, Titan Page

### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|
| Titan Name			 | Titan_Name__c	 | text						 | Core            |
| Technology			 | Technology__c	 | Global Picklist | Core            |
| Number of Skills | Number_of_Skills| Roll-up				 | Core            |
| Number Completed | Number_Completed| formula				 | Core            |
| Number Remaining | Number_Remaining| formula				 | Core            |
| Curriculum       | Curriculum__c   | Lookup          | Core            |


### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|

  