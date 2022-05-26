#  LWC Components 
(Updated by Iteration XII)

[Back to PortfolioHub Documentation](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Documentation)

```
KEY: 
✔️: Documentation up to date    
❌: Documentation is outdated 
➖: Depreciated By Iteration XII (Archive on next iteration) 
```
Quick Access
* ✔️[portfolioHubHeroInfo](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfoliohubheroinfo)
* ✔️[aboutMeCMP](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#aboutmecmp)
* ✔️[aboutMeCheckBoxes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#aboutmecheckboxes)
* ➖[progressbar](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#progressbar)
* ➖[strengths](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#strengths)
* ✔️[skills](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#skills)
* ✔️[portfolioeducation](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolioeducation)
* ➖[portfolioexperience](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolioexperience)
* ➖[honorsAwardsCard](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#honorsawardscard)
* ✔️[lwcprojects](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#lwcprojects)
* ✔️[accomplishments](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#accomplishments)
* ✔️[portfolioNavbar](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolionavbar)
* ✔️[portfolioNotifications](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#portfolionotifications)
* ✔️[checkboxes](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#checkboxes)
* ✔️[masteriesAndFeats](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#masteriesandfeats)
* ➖[progressbarskillmatrix](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#progressbarskillmatrix)
* ➖[relocateRemoteCheck](https://github.com/revaturelabs/TrialoftheTitans/wiki/Portfolio-Hub-Lightning-Web-Components#relocateRemoteCheck)

### portfolioHubHeroInfo
Description:
* Shows basic info about the User/Hero: Name (editable), title, profile picture, and any certifications the user/hero has earned. When a team is in the lead the background color of the header changes to that team's main color.

Variables/properties:
```js
    // Conditional rendering
    isEditing = false;
    isShowingCertList = false;
    isCertListEmpty = true;

    // record-edit-form
    objectApiName = 'User';
    recordId; // from Wire
    nameField = NAME_FIELD;

    // Hero info properties for wire service response
    wireResponse;                       // Holds data from wire to refresh with refreshApex()

    @track profileImgSrc;               // Url to profile image resource    (User.FullPhotoUrl)
    @track heroName;                    // Name to display                  (User.Name)
    @track heroTitle;                   // Prospective job title            (Account?)
    @track certList;                    // If user has certification, show under name/title
```
Methods:
```js
    /**
     * Get Hero info from org
     *      profile img source
     *      hero name
     *      hero job title
     */
    @wire(getBasicUserInfo) 
    getHeroInfo(value)

    /**
     * Get certification data from org
     *      Image Url
     *      Name
     *      Date Issued]
     */
    @wire(getCertifications)
    certifications({ error, data })
```

Apex/Objects
```java
    UserInfoHelper.cls

    // [SELECT Id,Name,FullPhotoUrl FROM User LIMIT 1][0]
    public static User getBasicUserInfo() {}

    /** 
     *  [
     *      SELECT Image_URL__c,Certification_Exam__r.Name,Date_Issued__c 
     *      FROM Certification__c 
     *      WHERE User__c = :UserInfo.getUserId()
     *  ]
     */
    public static List<Certification__c> getCertifications() {}
```


***

### aboutMeCMP
Description: 

This component allows the user to create an “about me” section,  which is a brief segment in the resume that describes the greatest strengths and showcases the greatest professional accomplishments. We made use of the lightning-input-rich-text component which creates a rich text editor based on the Quill JS library, enabling the user to add, edit, format, and delete rich text. After the record is saved, the data is presented to the user making use of the lightning-formatted-rich-text component, which is a read-only representation of rich text. 

Variables: 

    @track error: This variable holds any error that may occurs during the transaction.
    @track editbutton: Boolean variable that allows to conditional render the "About Me" section.
    @track myVal: This variable holds the API of the About_Me__c field;
    @track wirevalue: this variable holds data from the wire to use with the refreshApex() method.
    @track aboutMeRecord: Rich text type variable that holds the rich text inputted by the user. 

Methods:

    handleEditIcon(): This method allows to conditional render fields of the component.
    handleAboutMeChange(event): This method keeps track of the changes in the About_Me__c.
    handleCancel(event): This method handles the action to take once the user makes click on the cancel button. 
    Changes are not committed to the Org.
    handleSaveAboutMe(): This method commits changes to the Org once the user clicks on it.

Classes:
 
 AboutMeCreationController : This class has 3 methods 
 public static void createAboutMeSection(String aboutMeRecInput): This method includes a Soql query to the database to create 
 a new About_Me__c.
 public static void updateAboutMeSection(String aboutMeRecInput): This Method includes a Soql query to the database to update
 an About_Me__c that was previously created. 
 public static List<About_Me_Record__c> getAboutMeRecord(): This method includes a Soql query to the database to retrieve data
 from the About_Me custom object associated to the current user.

***
### aboutmecheckboxes
Description:
* 

Variables: 
* 

Methods:
* 

***
### progressbar
Description:
**(DEPRECIATED by Iteration XII)**

Variables: 
* 

Methods:
* 

***

### strengths
Description:
**(DEPRECIATED by Iteration XII)**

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
* @track isModalOpen: Boolean variable that controls the conditional rendering of the category modal.
* @track isSkillsModalOpen: Boolean variable that controls the conditional rendering of the skills modal.
* @track wireRes: holds data from the wire to use with the refreshApex() method.
* Variables for record-edit forms
  * objectName: variable that stores the API name of the Custom_Skill__c object.
  * nameField: variable that stores the API name of the Custom_Skill__c name field.
  * skillCategory: variable that stores the API name of the Custom_Skill__c category field.
  * skillUser: variable that stores the API name of the Custom_Skill__c user field.
  * skillProgress: variable that stores the API name of the Custom_Skill__c progress field.
  * categoryObject: variable that stores the API name of the Category__c object.
  * categoryName: variable that stores the API name of the Category__c name field.
  * categoryUser: variable that stores the API name of the Category__c user field.

Methods:
* handleSuccess(): presents a toast event on submission of the category record-edit-form and refreshes apex.
* handleSkillSuccess(): presents a toast event on submission of the custom skill record-edit-form and refreshes apex.
* openModal(): changes isModalOpen to true.
* closeModal(): changes isModalOpen to false.
* closeSkillsModal(): changes isSkillsModalOpen to false.
* openSkillsModal(): changes isSkillsModalOpen to true.
* handleDelete(event): calls the deleteRecord method with the value parameter passed down by the event holding the id of the Category__c, and refreshes apex.
* handleDeleteSkill(event): calls the deleteRecord method with the value parameter passed down by the event holding the id of the Custom_Skill__c and refreshes apex.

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
* Shows the education credentials of a person.
* Displays a modal when the plus icon is clicked.
* User can cancel input however, once they click an entry is made to the component, and the record is saved.
* An entry can be deleted by clicking on the trash on the right-hand side of each entry.
* Click a button to switch between certification and education
* XII Update: Section renamed to be called "honors" in the app instead of education

Variables:
* modalChecker: boolean, used for conditional rendering of modal.
* educationObject: references the imported Education__c custom object.
* userField: references the imported User field.
* educationField: references the imported Education field.
* majorField: references the imported Major field.
* degreeField: references the imported Degree field.
* gpaField: references the imported  Gpa field.
* dateGraduatedField: references the imported  DateGraduated field.
* education: holder for the wire data.
* wireValue: used in the wire method.

Methods:
* educationList(): used for the wire method.
* modalOpener(): used to open the modal, changes modalChecker value to true.
* modalCloser(): used to close the modal, changes modalChecker value to false.
* handleSuccess(): used when clicking save on the form. Creates or updates a record and does a toast event.
* handleDelete(): used when clicking on the trash icon of the component. Deletes entry and does a toast event.

Apex Classes:
* GetEducationInformation: contains the returnEducationList() method that provides the education data.

Apex Trigger:
* educationUserTrigger: done on the Education__c object and connects entry to a user.
***

### portfolioexperience
Description:
**(DEPRECIATED by Iteration XII)**
* Shows the employment history of a person.
* Displays a modal when the plus icon is clicked.
* User can cancel input, however once they click an entry is made to the component and record is saved.
* An entry can be deleted by clicking on the trash on the right hand side of each entry.

Variables:
* modalChecker: boolean, used for conditional rendering of modal.
* experienceObject: references the imported Experience__c custom object.
* companyField: references the imported Company field.
* positionField: references the imported Position field.
* startDateField: references the imported Start_Date field.
* endDateField: references the imported End_Date field.
* experience: holder for the wire data.
* wireValue: used in the method.

Methods:
* experienceList(): used for the wire method.
* modalOpener(): used to open the modal, changes modalChecker value to true.
* modalCloser(): used to close the modal, changes modalChecker value to false.
* handleSuccess(): used when clicking save on the form. Creates or updates a record and does a toast event.
* handleDelete(): used when clicking on the trash icon of the component. Deletes entry and does a toast event.

Apex Classes:
* GetExperienceInformation: contains the returnExperienceList() method that provides the experience data.

Apex Trigger:
* experienceUserTrigger: done on the Experience__c object and connects entry to a user.


***

### honorsAwardsCard
Description: 
**(DEPRECIATED by Iteration XII)**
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
### accomplishments
Description: 
* Displays totals for:
     * Feats completed
     * Number of Titans conquered
     * Trials completed
     * Arete Score
Currently, this only has placeholders and was not fully implemented in Iteration XII to be fully functional.

Variables: 
* 

Methods:
* 

***
### portfolionavbar
Description:
A navbar that houses the "go to home" button that should redirect the hero back the home ToTT page. Also houses the portfolioNotifications.

Variables: 
* 

Methods:
* 

***
### portfolionotifications
Description:
Provides notifications for the Hero to see and is located on the portfolioNavbar

Variables: 
* 

Methods:
* 

***
### checkboxes
Description:
these are the checkboxes where the hero can show that they are willing to work remotely or relocate. In a future iteration (not completed in iteration XII) the employer should be able to filter heros by this checkbox.

Variables: 
* 

Methods:
* 

***
### masteriesandfeats
Description:
Tabs to switch between showing the masteriesTab component and the feats component

Variables: 
* 

Methods:
* 

***
### progressbarskillmatrix
Description:
**(DEPRECIATED by Iteration XII)**

Variables: 
* 

Methods:
* 

***
### relocateRemoteCheck
Description:
**(DEPRECIATED by Iteration XII)**

Variables: 
* 

Methods:
* 

***


***