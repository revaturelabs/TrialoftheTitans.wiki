#  LWC Components Updated by Iteration XI

[Back to PortfolioHub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Documentation)

```
KEY: 
✔️: Documentation up to date    
❌: Documentation is outdated 
```
Quick Access
* ✔️[portfolioHubHeroInfo](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfoliohubheroinfo)
* ✔️[aboutMeCMP](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#aboutmecmp)
* ✔️[strengths](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#strengths)
* ✔️[skills](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#skills)
* ✔️[portfolioeducation](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolioeducation)
* ✔️[portfolioexperience](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolioexperience)
* ✔️[honorsAwardsCard](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#honorsawardscard)
* ✔️[lwcprojects](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#lwcprojects)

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

Methods:
* handleSuccess():
* handleSkillSuccess():
* openModal():
* closeModal():
* submitDetails():
* closeSkillsModal():
* openSkillsModal():
* handleDelete(event):
* handleDeleteSkill(event):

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
* Displays and honors and awards the client wishes to showcase
* Add button brings up modal with LWC record-edit-form to fill out award name and date received.
* Save button stores information on the Portfolio page, as well as in a custom object Award__c within Salesforce org.
* Delete button deletes information on the Portfolio page, as well as the record with the Award__C object.

Variables:
* isShowingModal: Boolean value that changes either open or close modal
* awardsList: Used to retrieve data.
* nameField: Equal to the name field on the object record
* receivedDate: Equal to the date field on the object record
* wireValue:  Necessary to use refreshapex function.

Methods:
* openModal(): Method that opens the modal by switching Boolean value to true.
* closeModal(): Method that closes the modal by switching the Boolean value to false.
* handleSuccess(): Saves the value to the page and sends to org. Also closed modal.
* handleDelete(): Deletes value from the page and the org. Also shows toast event.

Classes:
* honorsAwardsCardHelper.cls:
  * Retrieves the Award Name and Date Received with a given user.

Triggers:
* updateUserTrigger.trigger:
  * Trigger that inserts the user ID in the Award object when a new record is created.

Custom Object:
* Award__c:
  * Used to store the Award Name and Date Received fields on the component to the org. Includes the following custom / standard fields:
    * Date Received (API: Date_Received__c) -- Stores the date the award was received
     * User (API: User__c) Records the user who is on the org
     * Award Name (API: Name) -- Standard text field that stores the name of the award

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

Methods:
* handleChange(event) - saves whatever the user writes
* handleSaveProject(e) - updates the project desc when user hits save
* deleteProject(e) - deletes project when user clicks delete
* createProject() - adds a new project when user creates new project
* showAddModal() - toggels the add new project modal
* newProjectName(e) - saves new project name user entered
* showAllModal() - toggels the show all projects modal and makes call to apex class to get those projects

Classes:
* portfolioProjectHelper.cls
  * APEX class to fetch the projects that the user owns based on the User custom field on the Projects object. Also includes methods to delete and update projects. 

***



***