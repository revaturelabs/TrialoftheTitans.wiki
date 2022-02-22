***
# Iteration X (New)

## Titan Hub LWC Component Documentation
   * **titanHubPage** _(Iteration 10)_
        - Container component for Titan Hub, holds all components listed below
        - Receives record Ids for Titan and current User
        - Handles passing navigation information to Exam Page

   * **examComparison** _(Iteration 9)_
        - Displays a chart of recently taken exams and their results
        - Contains mouse hover effects
        - Implements the D3 data package for displaying results

   * **titanHubCertDetails** _(Iteration 9)_
        - Displays the current User's Certification Details

   * **titanPagePortDetails** _(Iteration 9)_
        - Displays the current User's Portfolio Details

   * **titanSummary** _(Iteration 9)_
        - Container for bulk information about Titan
        - lectureNotes and videoTutorial contained within tabs

   * **lectureNotes** _(Iteration 9)_
        - Currently displays filler text from wireframes

   * **videoTutorial** _(Iteration 9)_
        - Displays a current video and carousel of video options
        - Uses the Video__c object to display embedded videos

   * **lwcPathToTitan** _(Iteration 10)_
        - Dynamic list of Exams (can be expanded to hold other challenges as per wireframe)
        - List renders in order of Exam Result Status : Unassigned, Assigned, Completed (color-coded)
        - Hover effect to emphasize, with an on-click to navigate to desired Exam

## Titan Hub Aura Component Documentation
   * HeroResultsPage (Modification done for Hero Hub Package)
        - Exposed HeroResultPage.cmp on the Experience site for it to be configured as a theme on the HeroHub page.

## Titan Hub Apex Class Documentation
   * **ExamTriggerHelper** _(Iteration 10)_
        - Helper Class to ExamTrigger
        - Generates Exam_Result__c whenever an Exam is created for each Account that is connected to the Titan the Exam is on

   * **PathToTitanController** _(Iteration 10)_
        - Retrieves information to fill in Hero Details and retrieve Exam List to Display
        - Exam List is comprised of Exam_Result__c objects to Handle both Status and Exam Id characteristics

   * **ExamComparisonController** _(Iteration 9)_
        - Retrieves Exam List to Display in chart

   * **TitanHubCertDetailsController** _(Iteration 9)_
        - Retrieves Certification Details related to the Titan's topics

   * **titanPagePortDetailsHelper** _(Iteration 9)_
        - Retrieves Portfolio Details for the Titan's Skills, the User's Equivalencies, and their Exam Results

   * **VideoController** _(Iteration 9)_
        - Collects a list of all the Video__c records in the system

## Titan Hub Permission Sets Documentation

Object Settings (Read, View All)
* Exam Results
* Exams
* Videos
* Titans
* Curricula
* Titan Topics
* Skills
* Equivalencies
* Projects

Apex Classes
* ExamComparisonController.cls
* PathToTitanController.cls
* TitanHubCertDetailsController.cls
* titanPagePortDetailsHelper.cls
* Utils.cls
* VideoController.cls
* D3GrpChartController.cls

## Notes
   * Iteration 10 Assembled the components developed in Iteration 9 and Finished the functionality of the Titan Hub overall.
   * lwcPathToTitan and titanHubPage are the components with Development work done in Iteration 10
        - The other components had functionality, but no connection to one another
   * Overall function of the Page : 
        - Displays the Titan's summary information
        - Displays some of the Hero's (User) information, including past Exams, Certification, Portfolio
        - Provides a Visual representation of the Exams on the Titan and available to the Hero to take
        - Allows the Hero to navigate to the available exams

***

#  Previous Iterations
<details>

<summary>Click Me!</summary>

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> 
#### Component dependency chart
<a href="https://ibb.co/CbWT5bP"><img src="https://i.ibb.co/WksYWkV/Titan-Page-Package-Component-Dependency-Chart.png" alt="Titan-Page-Package-Component-Dependency-Chart" border="0" height="500px"></a>

***
###  Previous Iterations



Welcome to the Titans Team Documentation wiki, here we describe the individual bits and pieces of our whole Titans Page. The main goal of our page is to allow the logged-in Hero-User access to their respective Titans. The functionality simply allows the Hero to select any of the titans related to their Technology stack so they can view their exams and skills related to the selected titan. 

# Objects Necessary 
Description: Here are the objects that are necessary to be able to utilize our components. 

* Titan__c - This object contains all the information of the Titan that is related to the Cohort's curricula.
* Exam__c - This object consists of the information related to the exams, each titan can have multiple related exams. The exams are used to gauge the performance of our hero user. 
* Skill__c - This object contains data related to the skills, each titan can have multiple related skills. These skills are what the hero is expected to acquire in preparation for the exam. 
* Curriculum__c - The Curriculum Custom object is the bridge between the Titans and the hero, through this object we can query for the data related to the hero. 

# Apex Classes
Description: Here are the custom Apex classes that were created to be able to access the database and have server-side control. 

## TitanPageApexController
### Methods
* fetchUser - a server-side method that pulls the current user's name.
    * returns: String(User.Name)

* getTitans - a server-side method that queries for all the Titans in a user context.
    * returns: List<Titan__c>

* getExams - a server-side method that queries for all the exams related to the selected Titan.
    * Parameters: Id(titanId)
    * returns: List<Skill__c>

* getSkills - a server-side method that queries for all the skills related to the selected Titan.
    * Parameters: Id(titanId)
    * returns: List<Exam__c>

## ExamResultTriggerHandler
### Methods
* mapResultstoTitans - method to create map from exam results to Titans.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Titan__c>

* mapResultstoHeros - method to create map from exam results to Heroes.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, User>

* mapResultstoExams - method to create map from exam results to Exams.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Exam__c>

* mapResultstoAccounts - method to create map from exam results to Accounts.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Account>

# Aura Components Used
* TitansPageLanding
* ExamLanding
* LandingSkills

# TitansLandingPage
Description: This is the outermost component, the ExamsLanding and LandingSkills component are nested within it. In this component, the Hero-User should be able to get a user context view of the titans related to their  cohort'scurriculum.

### Attributes
* TitanList (Titan__c[]) - a List of the titans pertaining to the logged in user.
* AccountInfo(String) - a string that passes the information of the currently logged in user.
* examsList (Exams__c[]) - a list of the Exams that relate to the specific titan that is selected.

### Helper Methods
All Handler methods are referenced in the TitansLandingPage Controller as c"name of method" (i.e. cSetTitans)
* hSetTitans - a method that sets the list of queried titans to the TitanList attribute.
* hSetExams - a method that sets the list of queried Exams to the examsList attribute.
* hSetName - a method that grabs the logged-in user's name and sets it to the AccountInfo attribute.
* hNavigate - a method that allows, onclick, the skills and exams to populate once a Titan is selected.

### Events
* TitanPageLandingEvent - Used to discern which Titan we want to pul related information from.
    * activeTitan (Titan__c) - an object containing the data of the selected Titan.

# ExamsLanding
Description: This nested component should display the exams related to the Titan that the hero selects. 

### Attributes
* activeTitan (Titan__c) - this attribute contains the value of the Titan that was selected in the outermost component.
* examsList (Exam__c[]) - a list of the Exams that relate to the specific titan that is selected.

### Helper Methods
All Handler methods are referenced in the TitansLandingPage Controller as c"name of method" (i.e. cSetExams)
* hSetExams - a method that sets the list of queried Exams to the examsList attribute.

### Events
* ExamsLandingEvent - an event that takes the Id of the selected Titan so the ExamsLanding component can show the correct skills relating to the selected Titan.
    * titanId (Id) - an attribute that contains the Id of the selected Titan. 

# LandingSkills
Description: This nested component should display the skills related to the Titan that the hero selects. 

### Attributes
* activeTitan (Titan__c) - this attribute contains the value of the Titan that was selected in the outermost component.
* skillsList (Skills__c[]) - a list of the Skills that relate to the specific titan that is selected.


### Helper Methods
* hSetSkills -  a method that sets the list of queried Skills to the skillsList attribute.

### Events
* LandingSkillsEvent - an event that takes the Id of the selected Titan so the LandingSkills component can show the correct skills relating to the selected Titan.
    * titanId (Id) - an attribute that contains the Id of the selected Titan. 

# Technologies Used
1. Apex
2. Salesforce
3. Visual Studio Code
4. Figma

<details/>
