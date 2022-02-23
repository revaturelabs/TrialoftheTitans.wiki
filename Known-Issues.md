***
# Iteration X (New)

## Exam Interview
* Confetti may overwork computer.
* Submitting the exam only works for assigned exams.
* Completed Exams & Submitting Exams should lead to result page.

## Titan Hub
* Titan path should be expanded to include challenges and other QC features

## Data Model
1. Junction box between Titan and Exam objects.
![Data Model Suggestion](https://user-images.githubusercontent.com/95704756/154524129-3d8ebea4-25b1-4e89-98b6-3e01c8f70417.png)

![](https://github.com/revaturelabs/TrialoftheTitans/issues/455#issue-1147264541)

2. Junction box between Curriculum and Titan.
 The document [here](https://github.com/revaturelabs/TrialoftheTitans/blob/main/README.md) shows that Management and Oracles(trainers) are curriculum builders. The current state of the Curriculum object needs to be developed further to align with Curriculum as representing a program of study - defining its Titans and Skills covered. 
 Titan object controls the sequencing of titans that lookup to a Curriculum through its Required Titan field and right now, hence cannot allow multiple prerequisites. Put a Curriculum-Titan-Titan junction box between Curriculum and Titan that represents that mapping of prerequisite Titan to the requiring Titan. A Titan without prerequisites maps to a null object.

![unknown](https://user-images.githubusercontent.com/95704756/155209728-8695a9ca-4922-4814-bed5-1ba0be020a5a.png)

3. Remove floating objects or develop their functionality.

4. Further develop the Curriculum object.

***

#  Previous Iterations
<details>

<summary>Click Me!</summary>

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" />

* Package based development needs to be cleaned up significantly. Having the objects all in separate packages, as it is now, means that trying to manage source for layouts or profiles is problematic. Could have other unknown repercussions as well. It is this author's opinion that all objects, layouts, and profiles (at the least) should be in the core package. Any main functionality for the experience site (think all the functionality for a single screen/page) could be its own package. (granted this is all debatable. Do what makes the most sense for the project as it evolves.)

* For some reason, the account standard object was used to represent user/hero accounts. This is not ideal. When users self register on an experience site they must be assigned to an account. Not be an account record themselves. (Very big issue; not sure how many instances are used in code with "account" standard object representing a user; user object should represent users) You can see the implications with this issue by the convoluted site setup process.

* Many unused components. Some components/packages are either commented out or not included in the main app tree at all. (not sure if this is due to being deprecated or simply broken and forgotten. Some pieces are simply not ready for primetime, even in their AURA iteration. These will need reworking.)


***
### Previous Iterations

## Core Package
 - Versioning not possible due to issues with the Account object and inability to install because of an unknown Address Object. 
 - Profiles to Permission Set Group and Permission sets to Permission Set Groups need to be assigned through a trigger to be able to easily set up users.  

## Hero Hub Package

### Communication Component
  - Community users are unable to be added to Chatter groups. More research is needed in a solution, as nothing appears to be prohibiting these users from being included as long as the box is ticked in the Chatter group to allow them and the group is marked as private.

### Hero Hub Controller
  - Testing not to 100%;
  - Issues with Exception catching, need to test against more edge cases. 
  - Returned an error if exams didn't have answers or exam results. 

### Titan Slayer
  - Styling issues
     - Amplifire height issues
     - Height issues when squads are only 1.
     - Potential use of icons in Vanquish flags.
### Hero Journey 
  - Exams must be ordered in a new fashion(suggest index number for simplicity, currently done by Next_Exam__c)
  - Tie exam Id to exam to be taken with Exam Package addition.

### Progress Chart/ Performance Chart
  - Styling
    - Centering charts on overview
    - Color and line changes on Performance Chart.

## Titan Page Package
  - Testing Controller not to 100%
  - Style to Hero Hub or vice-versus

<details/>
 


