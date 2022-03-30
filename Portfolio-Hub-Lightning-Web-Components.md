#  LWC Components Updated by Iteration XI

[Back to PortfolioHub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Documentation)

```
KEY: 
✔️: Documentation up to date    
❌: Documentation is outdated 
```
Quick Access
* ✔️portfolioHubHeroInfo
* ✔️aboutMeCMP
* ✔️strengths
* ✔️skills
* ✔️portfolioeducation
* ✔️portfolioexperience
* ✔️honorsAwardsCard
* ✔️lwcprojects

### portfolioHubHeroInfo
Description:
* 

Variables/properties:
* 

Internal variables/properties:
* 


* Object for display:  
  * 

***

### aboutMeCMP
Description:
* 

Variables: 
* 

Methods:
* 

***

### strengths
Description:
* 

Variables: 
* 

Methods: 
* 

***

### skills
Description:
* Displays custom skills organized in categories for client to view.
* Brings up modal to add new skill or category.
* Has progress bar for each skill that is editable and changes the Progress field on the Custom_Skill__c object. 
* Can delete categories and skills. 


Variables:
* category: the value that stores the data from the wire
* valueId:
* progressNumber:
* progressNum: 
* isModalOpen: 
* isSkillsModalOpen: 
* wireRes: 
* objectName:
* nameField: 
* skillCategory: 
* skillUser: 
* skillProgress: 
* categoryObject: 
* categoryName: 
* categoryUser: 

Classes:
* TestDataClass.cls
  * APEX class to fetch the names of the skills and categories, as well as the skill number and progress. Also includes the setter method for the progress bar. 

Fields needed on the Custom_Skill__c custom object for functionality:
* Field Label    Name          ------Text Area
  * API Name :   Name
* Field Label    Skill Number  -------Auto Number
  * API Name :   Skill_Number__c 
* Field Label    Progress      -------Number
  * API Name :   Progress__c

Fields needed on the Category__c custom object for functionality:
* Field Label    Name          ------Text Area
  * API Name    Name


***

### portfolioeducation
Description:
* 

Variables:
*

Methods:
* 

***

### portfolioexperience
Description:
* 

Variables:
* 

Following variables are passed by parent component:
*

Methods:
* 

***

### honorsAwardsCard
Description: 
* 

Variables:
* 

Methods:
* 

***

### lwcprojects

Description: 
* Displays latest 3 projects by default
* User can edit project descriptions by clicking save under the rich text area 
* Add button opens up a modal to make a new project
* Delete button to delete a project
* List button to display all projects in a modal

Variables:
*  wirevalue - a variable to allow refreshapex to work
*  projects - stores the list of the latest 3  projects
*  exist - boolean to check if any projects are returned from the apex class
*  projectDesc - stores any changes the user does to a project description
*  error - stores any errors that come from the apex class
*  projectName - stores the name of the project the user wants to delete
*  AddModal - boolean to toggel the adding new project modal
*  AllModal - boolean to toggel the show all projects modal
*  newProjectNameVAR - stores the name of the new project the user wants to add
*  AllProjects - stores the list of all the projects

Classes:
* portfolioProjectHelper.cls
  * APEX class to fetch the projects that the user owns based on the User custom field on the Projects object. Also includes methods to delete and update projects. 

***



***