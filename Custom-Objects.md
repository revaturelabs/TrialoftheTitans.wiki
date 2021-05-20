## Titan
### API Name: Titan__c


| Required Fields  |                 |                 |
|------------------|-----------------|-----------------|
| Label            | API Name        | Data Type       |

| Optional Fields        |                           |                     |
|------------------------|---------------------------|---------------------|
| Label                  | API Name                  | Data Type           |
| Curriculum             | Curriculum__c             | Lookup              |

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







