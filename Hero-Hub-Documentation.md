***
# Iteration X (New)

## Hero Hub LWC Component Documentation
   * titanDisplayBar
        - Navigation functionality to the Titan Hub page & Exam Interview page.
        - Updated the handleOverview() and handleAdvance() function in the .js file.
        - handleOverview() gets the titanId and accountId.
        - handleAdvance() gets the examId and accountId.
        - Updated the CSS.

   * sideBar
        - Updated the CSS in accordance with the expected wireframe.
   
## Hero Hub Aura Component Documentation
   * HeroResultsPage (TrialoftheTitansPackage)
        - Exposed HeroResultPage.cmp on the Experience site for it to be configured as a theme on the HeroHub page.

## Hero Hub Apex Class Documentation
   * titanDisplayController.cls
        - Updated the function getUserNextExam to get the titanId and userId.
        - SOQL was used in Exam_Result__c to pull the titanId(Titan__c) and userId(Account__c).
        - SOQL was used in Exam__c to pull the titanId.

## Hero Hub Permission Sets Documentation
Security Access is needed for these classes and objects:

Apex Classes
* headerHelper.cls
* sideBarHelper.cls
* sideBarHelperTest.cls
* titanDisplayController.cls
* updatedCohortLeaderboardHandler.cls
* updatedSquadLeaderboardHandler.cls
* updatedTeamLeaderboardHandler.cls        

These 2 classes are located in TrialoftheTitansPackage/classes

* D3GrpChartController.cls

Objects (Read, View All)
* Account
* Cohort_Week__c
* Education__c
* Squad__c
* Titan__c
* Weekly_Arete__c

## Notes
   * Iteration 6 Hero Hub dependency chart is relevant. View Previous Iterations section below.
   * No modifications made to Communication Suite.
   * No modifications made to Portfolio Feature.

***

#  Previous Iterations
<details>

<summary>Click Me!</summary>

## <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> 
## HeroHub Dependency Chart

This package has the pageContainer.cmp, the main container that houses the entire app.

<a href="https://ibb.co/zRH0QHd"><img src="https://i.ibb.co/wWrxBrt/Hero-Hub-Dependencies.png" alt="Hero-Hub-Dependencies" border="0"></a>


##  OTHER ITERATIONS

## Style Variables
Append -primary or -secondary to retrieve the appropriate color. 
Must be within var( ) statement.
* --user-team: The team colors of the current context user
* --lead-team: The team colors of the current leading team
* --alchemy : The team colors of Team Alchemy
* --amplifire : The team colors of Team Amplifire
* --synergy : The team colors of Team Synergy
* --vanquish : The team colors of Team Vanquish

## Hero Hub Style changes
![Trial of the Titans Differing Styles](https://media.giphy.com/media/bCt0MiXilMHPQpt987/giphy.gif)
## Communication Suite
### Events
* TabSelectEvent - Used to notify the outer components that a tab has been selected.
  * tabName (String) - A string containing the name of the selected tab.
* MessageSendEvent - Used to notify the other components that a message has been sent to the active group.
  * message (String) - A string containing the message contents.
  * activeTab (String) - A string containing the name of the active tab.
### Communication
Description: Used to show the current context user's chatter feed and create new chatter messages.

Attributes:
* userGroups (Object[]) - A list of CollaborationGroup's storing the chatter group id and name for all chatter groups the context user is a member of.
* lastInterval (String) - A string containing the last interval from setInterval so that it can be cleared when a new group is selected.

Private Methods:
* DoInit - Used to initialize the component with the groups the context user is in.
* OnHeaderClick - Used to collapse and shrink the feed box.
* ChangeTabs - Handles the TabSelectEvent and populates the chatter messages with the new tab group.
* SendMessage - Handles the MessageSendEvent and posts the message to the active chatter group

Helper Methods:
* ExpandFeed - Swaps the feed classes to expand the feed box.
* CollapseFeed - Swaps the feed classes to collapse the feed box.
* ExtractAndSetGroupNames - Gets the names of groups from a list of CollaborationGroup's and populates tabs with them.
* GetGroupIdFromTabName - Given a valid name for a group, returns that group's ID. Otherwise, returns an empty string.
* RefreshFeed - Retrieves the content from the input group ID and refreshes the content view.

### CommunicationFeedControl
Description: Used to control the display of group tabs, message composition, and chatter messages.

Attributes:
* tabs (String[]) - A list of tabs to display representing the names of the context user's chatter groups.
* activeTab (String) - A string containing the tab that is currently selected.
* currentContent (Object[]) - A list of FeedItem's containing the content for CommunicationFeedItem components to display.
* loading (Boolean) - Controls whether the loading spinner should be rendered.

Private Methods:
* NewTabLoad - Used to display the loading spinner when the TabSelectEvent is fired.
* NewMessasgeLoad - Used to display the loading spinner when the MessageSendEvent is fired.

Public Methods:
* PopulateTabs - Used to populate the list that contains all of the tab names.
* SwapTabs - Used to swap active tabs to the selected tab.
* AddPostedMessage - Used to add a message to the content list of the active tab. Note that this method is visual only, it will not actually post the message to the chatter group. Use the SendMessage method of the Communication component to send a message via a MessageSendEvent.

### CommunicationFeedItem
Description: Used to display chatter messages from a chatter group.

Attributes:
* content (Object) - A FeedItem containing the content for this component to display

Contains No Methods

### CommunicationFeedTab
Description: Used to create a tab containing a group the context user is a part of.

Attributes:
* index (Integer) - An integer describing where in the tab list the tab resides.
* tabName (String) - The name of the tab that the tab should display.
* activeTab (String) - The currently selected tab.

Private Methods:
* TabSelected - Fires the tab selected event when a non-active tab is clicked.

### CommunicationFeedCompose
Description: Used to create a text area for the user to input their desired chatter message and send that message.

Attributes:
* activeTab (String) - The currently selected tab.

Private Methods: 
* SubmitMessage - Retrieves the text input, clears the text box and fires the MessageSendEvent.

## Hero Journey

### Events
- TitanClickedEvent - Used to notify the GamePath component that a tab has been clicked in order to load the appropriate exam data.
    - titan(String) - A string containing the name of the Titan that has been clicked.
- ExamClickedEvent - Used to notify the ExamStats component that an exam has been clicked in order to load data related to the exam.
    - exam(ExamList) - An object containing exam relevant data, including highsore, number of questions correct, total number of questions, etc.

### TitanTab
Description: Display for the individual tab of an assigned titan

Attributes:
- name(String) - Holds the name of the Titan 
- active(Boolean) - Holds a boolean representing whether to display the active tab styling or regular tab styling 

Private Methods:
- TitanClicked - Used to call javascript helper method to handle Titan clicked logic

Helper Methods:
- HandleClick - Handles the logic needed to fire the TitanClickedEvent and change the GamePath display accordingly

### GamePath
Description: Gamepath helps display a gamified version of the hero's progress on a particular titan div classes here can be broken down into components in a future iterations for increased markup readability displays are dependent on whether an exam has been passed, attempted but failed, assigned, or unassigned


Attributes:
- exams(Map) - Contains a list of all Titan exams and their respective information
- firstExam/finalExam(Map) - Hold the first and final exam of the exams list, respectively. They are seperated this way as they have a unique path style associated with them
- iterableExams(List<Map\>) - contains all Titan exams except for the first and final exam. Exams are iterated and have a check on whether the iteration value is even or odd to change the path display accordingly
- contextInfo(Map) - Contains data related to the currently logged in user
- active(String) - Helps with passing data as a parameter on exam click
- currentExams(List) - Contains a list of all exams related to the current Titan selected

Private Methods: 
- change - Calls TitanClicked when the currentExams attribute's data is changed
- TitanClicked - Used to call javascript helper method, HandleGameChange, to handle display change logic
- ExamClicked - Used to call javascript helper method, HandleExamClick, when an exam is clicked

Helper Methods:
- HandleGameChange - Goes through and sets attribute with the new data available if the tab clicked is not the 'Overview' tab
- HandleExamClick - Handles the logic needed to fire the ExamClickedEvent and change the GamePath display accordingly

### Progress Chart
Description: This radial bar chart presents the progress towards completing each titan. Visual it is similar to a pie chart that fills in slices as progress is made. 

Attributes:
- contextInfo(Map) - Contains data related to the currently logged in user. Passed in from Hero Journey component.
- scriptsLoaded(Bool) - Default: False, set to True when d3.js is loaded from static components.
- currentChart(string) - Stores the name of the chart currently in focus for use in the section header.

Private Methods:
- GenerateCircleBar - Delays the generation of the progress chart until scriptsLoaded and contextInfo are not null
- ScriptsLoaded - Sets scriptsLoaded to True when d3.js is successfully loaded
- HandleCLick - Toggles css class on the progress chart, sets the value of currentChart, and fires changeChart event with the value of currentChart

Helper Methods:
- ProgressChart - Generates a radial bar chart svg using d3.js

### Metrics
Description: A component to hold together the RadialChart and ExamStats components. These component's data will change depending on the exam selected.


### ExamStats
Description: ExamStats helps display information on the exam depending on whether the exam has been attempted, assigned, or unavailable to take yet.

Attributes:
- exam(String) - Holds the name of the exam
- totalAnswers(Integer) - Holds the total answers of an exam
- correctAnswers(Integer) - Holds the correct answers of an attempted exam
- score(Decimal) - Holds the score of the exam 
- assigned(Boolean) - Boolean value used to show the appropriate display depending on if an exam has been assigned to a hero
- attempted(Boolean) - Boolean value used to show the appropriate display if the exam has been attempted
- display(Boolean) - Boolean value used to hide the ExamStats display if a exam has yet to be clicked

Private Methods:
- ExamClicked - Handles the logic for when the application event, ExamClickedEvent, is fired to display approriate exam information

Helper Methods:
- DisplayStats - Goes through and sets attributes with the data given through the event parameter

### RadialChart
Description: Used to display Radial chart using d3.js

Attributes:
* titans (data) - contains data used from user context to generate chart. 

Methods: 
* SetUpChart will clean data and group according to data points needed in graph. 

# Hero Hub Apex Class Documentation

## CommunicationController
Description: This class is used to interface with the server in order to retrieve and create chatter posts.

Public Methods:
* GetGroups() - Returns all the chatter groups the current context user is a part of, or an empty list if they are a part of no chatter groups.
* GetGroupContent( String groupId ) - Returns all the chatter messages from the group id passed in, or an empty list if an invalid id is given.
* PostMessageToGroup( String groupId, String message ) - Posts the string passed into message to the group with the id passed in groupId. It will then return a FeedItem of the created message, or null if an invalid group was specified.

Private Methods:
* GetContextUserId() - Returns the id of the current context user.

- [x] Tests Written? 

Code Coverage: 100%

# Hero Hub Aura Component Documentation

## Portfolio Feature
Description: Portfolios have seven(7) sections to them. The design idea is to create a component for each section, and have a 
parent component that 'houses' them all.
We managed to make components that provide only a skeleton/visual outline for 6 of the 7 sections, they have no server-side functionality, i.e. no apex controllers. Each component represent one section and has the order they should appear in on the Portfolio/parent component. The only missing ones that you will need to create components for is the skill matrix section (5 of 7), and the 'parent app' for displaying them all.

* PortfolioHeader - 1 of 7. Name, job title, potential certification logos.
* PortfolioIndustryEquivs - 2 of 7 - Five of the following: Visual icon, skill name, skill equivalency in months.
* AboutMe - 3 of 7 - Large text area for describing yourself. NOTE: Does not properly render.
* PortfolioEduCert - 4 of 7 - College degrees, certifications, any relevant dates, logos, and URLs.
* PortfolioProjects - 6 of 7 - Description of Project work. Some data should be accessed via the appropriate Project__c object (Heading/description, and Environment/technologies). The rest is to be entered by the user (roles and responsibilities, and github link).
* PortfolioOtherExperiences - 7 of 7 - Other work experience. Company name, job title, start date, end date.

<details/>
