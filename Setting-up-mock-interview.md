Step 1:

 - Follow directions in [Site setup](https://github.com/revaturelabs/TrialoftheTitans/wiki/Site-Setup)

Step 2:

 - Assign admin permissions to and edit page layouts to have all items for
  - Mock interview selves
  - Feedback ditto
  - MI Question pools


 - Create a Gladius Maximus `Account` `Contact` and `user` (With System administrator profile)
 (Basically Contact account and username must all be the same and easiest way to do it is use Gladius Maximus)

Example harness app that would contain all 3
  <aura:application extends='force:slds'>
      <c:selfInterviewComponent />
      <c:publicVideos />
      <c:TrainerResultsAccordion />
  </aura:application>
