# Apex Classes
(Updated by Iteration XII)

[Back to PortfolioHub Documentation](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Documentation)

```
KEY: 
✔️: Documentation up to date    
❌: Documentation is outdated 
➖: Depreciated By Iteration XII (Archive on next iteration) 
```

Quick Access
* ✔️[UserInfoHelper.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#userinfohelper)
* ❌[AboutMeCreationController.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#aboutmecreationcontroller)
* ✔️[GetEquivalencies.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#getequivalencies)
* ✔️[TestDataClass.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#testdataclass)
* ✔️[GetEducationInformation.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#geteducationinformation)
* ✔️[GetExperiencesInformation.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#getexperiencesinformation)
* ✔️[honorsAwardsCardHelper.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#honorsawardscardhelper)
* ✔️[portfolioProjectHelper.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#portfolioprojecthelper)
* ✔️[portfolioHelper.cls](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#portfoliohelper)
* ❌[getCertificationInfo](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Apex-Classes#getcertificationinfo)

***

### UserInfoHelper
Description: 
* 

Public Methods:
* 

Private Methods:
* None

- [x] Tests Written? 

Code Coverage:

***

### AboutMeCreationController updates the checkboxes when the update button is pressed
Description: 
* 

Public Methods:
* updateRemote - updates the checkboxes when the update button is pressed

Private Methods:
*

- [ ] Tests Written? 

Code Coverage:


***

### GetEquivalencies
Description: 
* 

Public Methods:
* 

Private Methods:
* None

- [x] Tests Written? 

Code Coverage: 100%

***

### TestDataClass
Description: 
* This class is used to pull the names of each skill and category, as the Custom_Skill__c progress, and skill number fields. 
* The class also has a setter method that updates the progress field in each Custom_Skill__c object.

Public Methods:
* setProgress(String autonumber, Integer progress)
  * This method takes in an integer from the user input and a string of the auto number of a particular skill and sets the Progress__c field of that specific Custom_Skill__c to that integer. The Skill_Number__c field value is passed in as the autonumber to identify which Custom_Skill__c to update. 
* retrieveCategories()
  *  This method retrieves the Name field of all Category__c objects as well as the Name, Progress__c, and Skill_Number__c fields for every Custom_Skill__c object to use in a wire method and display in the Skill Matrix.

Private Methods:
* None

- [ ] Tests Written?

Code Coverage:

***

### GetEducationInformation
Description: 
* 

Public Methods:
* 

Private Methods:
* None

- [x] Tests Written?

Code Coverage: 100%

***

### GetExperienceInformation
Description: 
* 

Methods: 
* 

- [X] Tests Written?

Code Coverage 100%

***

### honorsAwardsCardHelper
Description: 
* 

Methods:
* 

- [X] Tests Written?

Code Coverage 100% 

***

### portfolioProjectHelper
Description: 
* 

Methods:
* 

- [X] Tests Written?

Code Coverage 100% 

***

### portfolioHelper
Description: 
* methods for the Project Componnent for the portfolio used to retrieve,add,edit and delete projects

Methods:
* getProjects() - returns latest 3 projects owned by the logged in user
* getALLProjects() - returns all projects owned by the logged in user
* createProjects(String newProjectName) - creates a new project record to the org
* setProjects(String ProjectInput, String projectName) - updates the description field for project in the org
* deleteProjects(String ProjectName) - deletes a project record

- [ ] Tests Written?
 

***

### getcertificationinfo
Description: 
calls in the portfolioeducation component to get the certification info needed

Public Methods:
* 

Private Methods:
*

- [ ] Tests Written? 

Code Coverage:

***



***