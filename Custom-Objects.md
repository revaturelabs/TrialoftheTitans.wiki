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

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |


| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Titan                  | Titan__c                  | Lookup              |

## Question Pool
### API Name: Question_Pool__c

| Required Fields  |                     |                 |
|------------------|---------------------|-----------------|
| Label            | API Name            | Data Type       |
| Question Pool    |Question_Pool_Exam__c| Master-Detail   |


| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |

## Question Assignment
### API Name: Question_Assignment__c

| Required Fields  |                     |                 |
|------------------|---------------------|-----------------|
| Label            | API Name            | Data Type       |
| Exam Question    | Exam_Question__c    | Master-Detail   |
| Question Pool    | Question_Pool__c    | Master-Detail   |


| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |

## Question Exam Assignment
### API Name: Exam_Question__c

| Required Fields  |                     |                 |
|------------------|---------------------|-----------------|
| Label            | API Name            | Data Type       |


| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Skill                  | Skill__c                  | Lookup              |

## Exam Result
### API Name: Exam_Result__c
 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |


| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Account                | Account__c                | Lookup(Account)     |
| Exam                   | Exam__c                   | Lookup(Exam)        |

## Hero Answer
### API Name: Hero_Answer__c
 

| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |
| Exam Question    | Exam_Question__c| Master_Detail(Exam Question)|
| Exam Result      | Exam_Result__c  | Master-Detail(Exam Result)|

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |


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





