# Objects
     ## Assessment__c : Object for 1on1, Project, and misc. Assessments
          Name : Text field for name of Assessment
          Type__c : Picklist field for type of Assessment (1on1, Project, Misc)
          Description__c : Description of Assessment
     ## HeroAssessment__c : Junction object for Hero (Account) and Assessment objects
          Assessment__c : MasterDetail Relationship to Assessment object
          Account : MasterDetail Relationship to the Account or Hero object
          Name : Autonumber Name of HeroAssessment
          Overall_Score__c : Overall Score Hero receives on Assessment
          Notes__c : Notes about score received
# Aura Components
     ## AssessmentCreation
     ## AssessmentHeroList
     ## AssessmentList
     ## CohortPageEditRecord
     ## CohortPageHeroAssessmentEditRecord
     ## ExamList
     ## HeroAssessmentCreation
# Apex Classes