# Exam Section: Completed List

* New ScratchOrg/Production Setup
    * Created Manifests
    * Removed previous iteration errors/typos

* Exam Reactivity
    * Buttons change color based input answer
    * Buttons change color when you move to another question

* Submit Button Functionality
    * Calls lwcPopupModal

* Submission Popup Modals
    * Responsive modal shown depending on result calculation
    * New lwcPopupModal Component
    * Fully documented code/comments
    * Not styled

* Cleaned up code
    * Commented all console.logs of previous iterations

* CSS ExamInterview update
    * Updated colors to fit salesforce theme
    * Repositioned components
    * Changed Fonts

* Data Factory
    * Changed Data Factory to create data for current data model 
    * Established instructions to enable proper test data generation
    * Wrote tests to allow Data Factory to be included in package

* Reporting for Titan Documentation
    * Fixed link to Titan Hub
    * Made links dynamic for each titan


# Exam Section: Incompleted List

* Exam Submission
    * Does not create or save hero answer records
    * Throws ‘internal server error’, uncheckable
    * Means exam result__c will not have a pass or fail calculated because it relies on a roll-up summary on hero_answer__c record.
    * Submit button reacts but does not submit

* Did not implement anything between exam questions to exam QA
    * Will document what needs to be done

* Next Question and Previous Question buttons on the Exams sometimes deactivate until one clicks-off of them

* (Possibly) Did not implement the connection from the main page to the portfolio
* Titan Hub Linked Documentation not able to be linked
* DataFactory does not include certification exam generation


# Portfolio Hub: Completed List
* Component showing Hero’s basic info
    * Hero’s name
      * Ability to change name
    * Hero’s title
    * Hero’s certifications, if they possess any
      * Added formula field for certifications list ui element
* Component allowing the user to add About Me info, or edit it if it already exists
    * Make component reactive to show when the Hero is editing
* Component showing an editable collection of user’s industry-equivalent “strengths”
    * Numbered score, ranging from 1-100
    * Bar-chart style visual representation of score
* Components showing work experience and education history
* Component to show skill levels pertaining to technologies from projects
    * Auto-populated by default, but editable
* Component showing projects that the Hero specifies
* Component showing any honors or awards that the Hero specifies


# Portfolio Hub: Incompleted List
* Separate views for portfolio hub based on profile of user viewing
    * Hero view is implemented, but not “employer” view