# Known Issues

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
 


