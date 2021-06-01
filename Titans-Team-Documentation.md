Welcome to the Titans Team Documentation wiki, here we describe the individual bits and pieces of our whole Titans Page. The main goal of our page is to allow the logged-in Hero-User access to their respective Titans. The functionality simply allows the Hero to select any of the titans related to their Technology stack so they can view their exams and skills related to the selected titan. 

# Objects Necessary 
Description: Here are the objects that are necessary to be able to utilize our components. 

* Titan__c - This object contains all the information of the Titan that is related to the Cohort's curricula.
* Exam__c - This object consists of the information related to the exams, each titan can have multiple related exams. The exams are used to gauge the performance of our hero user. 
* Skill__c - This object contains data related to the skills, each titan can have multiple related skills. These skills are what the hero is expected to acquire in preparation for the exam. 
* Curriculum__c - The Curriculum Custom object is the bridge between the Titans and the hero, through this object we can query for the data related to the hero. 

# Aura Components Used
* TitansPageLanding
* ExamLanding
* LandingSkills

# Apex Classes
## TitanPageApexController
### Methods
* fetchUser - a server-side method that pulls the current user's name.
* getTitans - a server-side method that queries for all the Titans in a user context.
* getExams - a server-side method that queries for all the exams related to the selected Titan.
* getSkills - a server-side method that queries for all the skills related to the selected Titan.

## ExamResultTriggerHandler
### Methods
* mapResultstoTitans: method to create map from exam results to Titans.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Titan__c>

* mapResultstoHeros: method to create map from exam results to Heroes.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, User>

* mapResultstoExams: method to create map from exam results to Exams.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Exam__c>

* mapResultstoAccounts: method to create map from exam results to Accounts.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Account>
# Apex Classes
## TitanPageApexController
### Methods
* fetchUser - a server-side method that pulls the current user's name.
* getTitans - a server-side method that queries for all the Titans in a user context.
* getExams - a server-side method that queries for all the exams related to the selected Titan.
* getSkills - a server-side method that queries for all the skills related to the selected Titan.

## ExamResultTriggerHandler
### Methods
* mapResultstoTitans: method to create map from exam results to Titans.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Titan__c>

* mapResultstoHeros: method to create map from exam results to Heroes.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, User>

* mapResultstoExams: method to create map from exam results to Exams.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Exam__c>

* mapResultstoAccounts: method to create map from exam results to Accounts.
    * Parameters: List<Exam_Result__c>
    * returns: Map<Exam_Result__c, Account>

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
* hRenderExams - 

### Events
* ExamsLandingEvent - an event that takes the Id of the selected Titan so the ExamsLanding component can show the correct skills relating to the selected Titan.

# LandingSkills
Description: This nested component should display the skills related to the Titan that the hero selects. 

### Attributes
* activeTitan (Titan__c) - this attribute contains the value of the Titan that was selected in the outermost component.
* skillsList (Skills__c[]) - a list of the Skills that relate to the specific titan that is selected.


### Helper Methods
* hRenderSkills - 
* hSetSkills -  a method that sets the list of queried Skills to the skillsList attribute.

### Events
* LandingSkillsEvent - an event that takes the Id of the selected Titan so the LandingSkills component can show the correct skills relating to the selected Titan.

# Technologies Used
1. Apex
2. Salesforce
3. Visual Studio Code
4. Figma

# Style Standards
[Apex Style Guide](https://hackmd.io/-PO2OOr1Q3ipaWF4rLBnlg)
<br/>
[Aura Components Style Guide](https://hackmd.io/_8Xio2EFQTCH40d6IbsCCQ)
<br/>
[HTML/CSS Style Guide](https://hackmd.io/aP0GiMi_Q8S-zWPrl8d7EQ)
<br/>
[Javascript Style Guide](https://hackmd.io/8NvumSgkRA29Azga37eEeQ)
