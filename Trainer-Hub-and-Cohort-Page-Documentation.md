# Objects
## Assessment__c
     Object for 1on1, Project, and misc. Assessments
### Fields
     Name : Text field for name of Assessment
     Type__c : Picklist field for type of Assessment (1on1, Project, Misc)
     Description__c : Description of Assessment
## HeroAssessment__c
     Junction object for Hero (Account) and Assessment objects
### Fields
     Assessment__c : MasterDetail Relationship to Assessment object
     Account : MasterDetail Relationship to the Account or Hero object
     Name : Autonumber Name of HeroAssessment
     Overall_Score__c : Overall Score Hero receives on Assessment
     Notes__c : Notes about score received
# Aura Components
## AssessmentCreation
     Component with form to create an Assessment record
## AssessmentHeroList
     Component with a list of Hero Assessment records
## AssessmentList
     Component with a list of Assessment records
## CohortPageEditRecord
     Component that displays and edits information about the selected Assessment record
## CohortPageHeroAssessmentEditRecord
     Component that displays and edits information about the selected Hero Assessment record
## ExamList
     Component with a list of Exam records
## HeroAssessmentCreation
     Component with form to create a Hero Assessment record
# Apex Classes