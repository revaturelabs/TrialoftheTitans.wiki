## Titan
### API Name: Titan__c


| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Curriculum             | Curriculum__c             | Lookup              |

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


## Curriculum
### API Name: Curriculum__c

### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|

### Optional Fields

| Label                  | API Name                  | Data Type           | In Package          |
|------------------------|---------------------------|---------------------|---------------------|
| Technology             | Technology__c             | Global Picklist     | Core                |

## Technology
### API Name: Technology__c

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Curriculum             | Curriculum__c             | Lookup              |

## Skill
### API Name: Skill__c

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |
| Titan            | Titan__c        | Master-Detail   |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |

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
| Label                  | API Name                  | Data Type           |	Exam	          |
| Titan                  | Titan__c                  | Lookup              |	Exam		  |
| Default Passing Grade  | Default_Passing_Grade__c  | Percent(3,0)        |	Exam		  |
| Default Time Limit     | Default_Time_Limit__c     | Number(18,0)        |	Exam	          |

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
| Options                | Options__c                | Text(255)           | Exam                |
| Question Text          | Question_Text__c          | Text Area (Long)    | Exam                |
| Question Title         | Question_Title__c         | Text Area (Long)    | Exam                |
| Question Type          | Question_Type__c          | Picklist            | Exam                |


## Exam Result
### API Name: Exam_Result__c

Dependant Package: Exam
Required In: Hero Hub, Exam, Titan Page

#### Required Fields

| Label            | API Name        | Data Type       | In Package      |
|------------------|-----------------|-----------------|-----------------|
|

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
|------------------------|---------------------------|---------------------|---------------------|
| Label                  | API Name                  | Data Type           | In Package          |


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


## Cohort
### API Name: Cohort__c
 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Curriculum             | Curriculum__c             | Lookup(Curriculum)  |


## Squad
### API Name: Squad__c
 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |
| Team             | Team__c         | Master-Detail(Team)|

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |

## Team
### API Name: Team__c
 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |





