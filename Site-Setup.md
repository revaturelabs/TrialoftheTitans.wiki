# Iteration 10 Update

Hero profile is not used as member for Site

# Iteration 9 Update

* Before Pushing to a scratch org create an experience cloud website. Then you can push all packages to org. DO NOT CHANGE PACKAGE ORDER.
* After push go to TrialoftheTitansPackage\aura\HeroResultPage.cmp and uncomment all the code present.
* Do it again at: TrialoftheTitansPackage\aura\PageContainer.cmp and uncomment the code between lines 44 to 50
* Re-push after doing so.

# Iteration 6 Update

Complete Development environment setup first.

Note: This setup is not ideal. It is convoluted and much of that is due to the Account standard object being used inappropriately. Please see [Known Issues](https://github.com/revaturelabs/TrialoftheTitans/wiki/Known-Issues)

* Open setup. Search digital experiences → All sites. Create a new site by choosing ‘Build Your Own’ (not LWR). It may take a minute. You should now be in ‘Builder’ - if not, navigate to it.
* Open the settings tab on the left (gear icon) → Theme → Configure
* Click the ‘New Theme Layout’ button on the bottom
* Enter a name and choose ‘Page Container’ from the drop-down list.
* Click the gear icon next to ‘Home’ in the top left of the browser.
* Check the ‘Override default theme layout’ checkbox
* Choose the name you entered in step C
* Publish the site (top right)
* Click the icon in the very top left of the page and choose administration
* Go to ‘Members’ and make sure Hero, System Administrator, and Customer Community User(maybe not needed) are added as members of the site. You may need to change the drop-down search from ‘internal’ to ‘all’ to find the correct profiles. Click Save.
* Still in Administration, navigate to the settings tab (top tab on the vertical menu to the left). Click ‘Activate’.
* Give your admin user a role, any role. “The man” was leftover from a previous batch.
* Create an account with name, squad, cohort, team, curriculum. This represents the “hero”. You’ll have to create new records for each of these as you create the account. 
Curriculum - any name
Cohort - any name, choose curriculum you just made
Team - Alchemy, Amplifire, Synergy, or Vanquish. Set colors for the team you selected:
vanquish-primary: #7aa7e9;
vanquish-secondary: #5f70b0;
amplifire-primary: #ef6363;
amplifire-secondary: #c24747;
alchemy-primary: #84b059;
alchemy-secondary: #539951;
synergy-primary: #ffdd00;
synergy-secondary: #fbb034;
Squad - any name, choose team you just made
* Save
* Create a contact within the account you just set up. The Contact name has to match the account name (i.e. if the Account is called John Doe, the Contact must be John Doe). This is very dumb but it’s the only way it works.
* Open the contact record you just made. In the top right, click the drop-down arrow and select “Enable Customer User”. 
This will take you to a New User screen. Set these fields:
First/Last name - leave the same (Account, Contact, User all must match)
Email - Set an email address you have access to
Username - whatever
User License - Customer Community
Profile - Hero
* Save
* Stay on the user page - click ‘Permission Set Assignments’ near the top left of the user page. Add: 
Core Hero Permissions
Hero - Exam Page Permissions
Hero - Hero Hub Permissions
Hero - Titan Page Permissions (These may not all be necessary but I don’t really want to look through every single permission to make sure)
* Search ‘Titans’ in the app launcher. Create a new titan. Populate these fields:
Titan Name - Any
Curriculum - The curriculum you created in step 3
Technology - Salesforce
First Exam - Create a new exam. Populate:
Exam Name - Any
Titan - Leave this blank for now
Default Passing Grade + Time Limit - Any
* Navigate to the ExamHub app in App Launcher → Exams tab. Find the exam you just created and populate the titan field with the titan you just created. This is also quite silly because there’s a double lookup relationship, but it is what it is.
Navigate to the Exam Questions tab. Create a new question. Fields:
All text area fields and Question Type - Anything
Titan - Titan you created earlier
Skill - Create a new skill
Titan - Titan you created earlier
All other fields - anything (not really sure what these fields do)
Save
* Navigate to Question Pools tab. Create a new one with any name.
* Navigate to Question Assignments tab. Create a new one. Fields:
Exam Question - Question you created in step 10
Question Pool - Pool you created in step 11
* Navigate to Exam Pool Assignments tab. Create new. Fields:
Exam - Exam created in step 8
Question Pool - Pool you created in step 11
* Navigate to Exam Results tab. Create new. Fields: 
Account - Hero account created in step 3
Exam - Exam created in step 9
Other fields - Anything
* Navigate to Hero Answers. Create new. Fields:
Exam Result - Result created in step 14
Exam Question - Question created in step 10
Answer Choice - Any (technically should be whatever you put as the correct answer in step 10)
Correct - Yes (for demo purposes)
* Navigate to the Contacts tab in the App Launcher and find the contact you set up in step 4 (this can also be done by following the ‘Contact’ link in the user you set up in step 6).
* In the same drop-down menu where you enabled the contact as a community user, select ‘Log in to Experience as User’
This will open the Experience site in the context of this Hero.
There are still a lot of issues with the site, but as we work on it, you will be able to see the progress in the context of the Hero user.


# Deprecated - Previous Iterations
Step 1:
  - Setup [basic site setup](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-the-required-setup) (must be done before any other setup)

Step 2: (Can be done in any order and any can be skipped, though all must be done for fully functional site)
 - Setup [Hero hub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-Hero-hub)
 - Setup [Hero hub admin user](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-default-user-for-experience-cloud-site)
 - Setup [Oracle hub](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-Trainer-hub)
 - Setup [Mock Interviews](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-mock-interview)
 - Setup [Code Assesments](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-code-assessment)