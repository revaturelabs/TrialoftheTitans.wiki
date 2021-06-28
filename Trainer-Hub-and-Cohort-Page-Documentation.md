# Objects
## Assessment__c
Object for 1on1, Project, and misc. Assessments
### Fields
* Name : Text field for name of Assessment
* Type__c : Picklist field for type of Assessment (1on1, Project, Misc)
* Description__c : Description of Assessment
## HeroAssessment__c
Junction object for Hero (Account) and Assessment objects
### Fields
* Assessment__c : MasterDetail Relationship to Assessment object
* Account : MasterDetail Relationship to the Account or Hero object
* Name : Autonumber Name of HeroAssessment
* Overall_Score__c : Overall Score Hero receives on Assessment
* Notes__c : Notes about score received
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
## AssessmentListController
Controller for Assessment List Component to be able to disply data from org on the component about each Assessment
### Methods
* AssessmentList() : Returns a List of all Assessment records
## AssessmentSetup
Apex Class used to setup dummy data; it is best to run UserAccountSetup.UserSetup() before using the methods in this class
### Methods
* Setup() : Creates Assessment and Hero Assessment records
* associateCohort() : Creates a Cohort record and links it to Account records
* QCSetup() : Creates QC Interview and QC Question Answer records
## ExamListController
Controller for Exam List Component to be able to display data from org on the component about Exam Results from each hero
### Methods
* ExamList() : Returns a List of all Exam Result records
* SearchExamList(String searchKey) : Returns a list of Exam Result records that match the search key
## HeroAssessmentListController
Controller for Hero Assessment List Component to be able to display data from org on the component
### Methods
* HeroList() : Returns a List of Hero Assessment records
* SearchHeroList(String searchKey) : Returns a List of Hero Assessment records that match the search key