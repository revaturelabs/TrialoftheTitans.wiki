Quick Access
* [QCHubDataFactory](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory)
* [QC_Question_Answer__c](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QC_Question_Answer__c)
* [QCHubHomeAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCHubHomeAuraController)
* [QCCohortWrapper](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCCohortWrapper)
* [QCInterviewCohortSelectionAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCInterviewCohortSelectionAuraController)
* [QCInterviewHeroReviewAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCInterviewHeroReviewAuraController)
* [QCInterviewQAAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCInterviewQAAuraController)
* [QCInterviewAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCInterviewAuraController)
* [QCHubController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCHubController)
* [QCSquadWrapper](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCSquadWrapper)
* [QCInterviewWrapper](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#QCInterviewWrapper)

Test Classes
* [Test_QCHubHomeAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#Test_QCHubHomeAuraController)
* [Test_QCICohortSelectionAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#Test_QCICohortSelectionAuraController)
* [Test_QCInterviewHeroReviewAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#Test_QCInterviewHeroReviewAuarController)
* [Test_QCInterviewQAAuraController](https://github.com/revaturelabs/TrialoftheTitans/wiki/QC-Hub-and-Interview-Apex-Classes#QCHubDataFactory#Test_QCInterviewAuraController)






### QCCohortWrapper 

Description:

Main data structure for retrieving cohort data. Contains cohort (Cohort__c sObject), squadMap (Map<String, List<Account>> - maps squad names to the list of heroes in each squad), and heroList (List<Account>).

### QCHubDataFactory 

Description:

Test data factory class. Used in test classes, and can also be used to add data to the org to work with. Creates a single cohort, with a specified name, 20 heroes for that cohort (based on the prefix provided), adds 1 interview for each hero, and creates 5 QC_Question_Answer__c's for each interview. Current limitations: 1) Does not add a score to QC_Interview__c, 2) Does not account for squads or teams.

### QCHubHomeAuraController  

Description:

Responsible for retrieving a Cohort list (on init) and a QCCohortWrapper (on Cohort selection in CohortButtons) for displaying analytics and conducting interviews. Note: QC_Interview__c records will need to be queried in the LoadCohortData method in order to display detailed analytics per-cohort.

### QCInterviewCohortSelectionAuraController 

Description:


### QCInterviewHeroReviewAuraController 

Description:


### QCInterviewQAAuraController 

Description:

 

Description:

The method for getting decks relies on the Week of the deck. By choosing the week that the hero is being interviewed, you will get a conglomeration of the questions for that week from the various decks questions created for that week.

### QCInterviewAuraController 

Description:

Deprecated.

### QCHubController 

Description:

Deprecated. Previous Apex controller for QCHubHome. Replaced with QCHubHomeAuraController.

### QCSquadWrapper 

Description:

Deprecated. Contains squad (Squad__c), and heroes (List<Account>) - originally intended to store a list of heroes with the squad that they are in (Account is not currently mapped to Squad__c). Could be revived, if desired.

### QCInterviewWrapper 

Description:

Deprecated. Contains qcInt (QC_Interview__c) and interviewQA (List<QC_Question_Answer__c>). Originally intended to serve as part of a massive CohortWrapper class that could store all possible data about a cohort, a list of which would be retrieved on init in QCHubHome to display QC statistics and analytics across all cohorts - removed in favor of using roll-up summary fields on Cohort__c, changing QC_Interview__c's lookup relationship to Cohort__c to a master-detail, and retrieving individual cohort data when a cohort is selected.

### QCHeroWrapper 

Description:

Deprecated.


### Test_QCHubHomeAuraController

Description:



### Test_QCICohortSelectionAuraController

Description:



### Test_QCInterviewHeroReviewAuraController

Description:



### Test_QCInterviewQAAuraController

Description:


