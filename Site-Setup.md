# Iteration X (New)
Once you finish setting up your dev. environment, do the following instructions

https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm

### Step 1. INSTALLING THE TRIALOFTHETITANSPACKAGE ONTO AN ORG
<details>
 <summary>Click to expand instructions!</summary>

* Install the TrialofthetitansPackage using the command in VS Code  
`sfdx force:package:install --package "TrialOfTheTitansPackage@0.1.0-5" --targetusername [name of your org's username]`  
OR  
* Go to your playground and go to settings by clicking your profile picture upper right  
![image](https://user-images.githubusercontent.com/95701866/155044179-6ab505fa-dc04-43ba-98c9-268e3f9caaca.png)
* Select `Install a Package` and enter the package id: `04t5f000000GsMdAAK` | Select ALL USERS 

![image](https://user-images.githubusercontent.com/95701866/155044054-a744acf9-d054-4b2b-b47b-fe3482b2fdc4.png)  
![image](https://user-images.githubusercontent.com/95701866/155044282-18271f45-be5e-4b08-a5b9-a628ecf7aae6.png)  

</details>


### Step 2. SETTING UP THE DIGITAL EXPERIENCE PART 1
 <details>
 <summary>Click to expand instructions!</summary>

* Go to Quick Find -> Type `Digital Experiences` -> `Settings` -> Check `Allow using standard external profiles for self-registration, user creation, and login`    
* Go to Quick Find -> Type `Digital Experiences` -> `All Sites` -> Make a new site using `New Button` -> Build your own ( Aura ) -> Enter any site name and url name  
</details>

### Step 3. DEPLOYING THE SUB-PACKAGES
 <details>
 <summary>Click to expand instructions!</summary>

There are 4 other sub-packages that needs to be deployed to a playground or scratch org.  

[ **ChartPackage, TitanHubPackage, HeroHubPackage, and ExamInterviewPackage** ]  
**DEPLOY ALL SEPARATE SUB-PACKAGES AT THE SAME TIME**

* If that doesn't work, deploy in the following order [ Chart -> ( Titan and Hero at the same time ) -> Exam Interview ]

Right click the folder and select `sfdx deploy source to org`  
![image](https://user-images.githubusercontent.com/95701866/155044736-d8f72eb2-c84f-419f-ad35-dfca41242446.png)
</details>

### Step 3.5 DEPLOY THESE UPDATED COMPONENTS SINCE TrialOfTheTitansPackage@0.1.0-5 USES OUTDATED VERSIONS IN ITS PACKAGE VERSION 
 <details>
 <summary>Click to expand instructions!</summary>

Reasons:  
* The TrialOfTheTitanspackage has the outdated aura component named `HeroResultPage` for the experience builder site  
* Extra fields were added on the Exam_Question__c object during Iteration-X with its ExamInterview Package
* In the package version of the `TrialOfTheTitansPackage@0.1.0-5`, there are outdated versions in there   

**DEPLOY THE FOLLOWING FIVE COMPONENTS MANUALLY **

_Right click the folder and select sfdx deploy source to org_  

1. TrialoftheTitansPackage\main\default -> \aura -> \HeroResultPage 
1. TrialoftheTitansPackage\main\default -> \globalValueSets 
1. TrialoftheTitansPackage\main\default -> \objects -> Exam_Question__c
1. TrialoftheTitansPackage\main\default -> \layouts -> Certification__c-Certification Layout.layout-meta.xml
1. TrialoftheTitansPackage\main\default -> \tabs -> Certification__c.tab-meta.xml
1. TrialoftheTitansPackage\main\default -> \objects -> Exam_Question__c.tab-meta.xml 
1. TrialoftheTitansPackage\main\default -> \classes -> SetTFOptions_Helper.tab-meta.xml 
1. TrialoftheTitansPackage\main\default -> \trigger -> SetTFOptions.tab-meta.xml 
1. TrialoftheTitans/TrialoftheTitansPackage/main/default/tabs/Video__c.tab-meta.xml
1. TrialoftheTitans\TitanHubPackage\main\default\objects\Video__c\fields
</details>

### Step 4. SETTING UP A COMMUNITY USER FOR THE EXPERIENCE SITE
 <details>
 <summary>Click to expand instructions!</summary>

* Go to Quick Find -> Type in `User` -> Click on the User under `Full Name` Category that is assigned `System Administrator` -> Click on `Edit` -> Assign `The Man` as the role  

* Click on the App Launcher ( the 3 x 3 dots on the upper left )  

* Type in `Accounts` in the search box  

* Create an Account using the `new` button on the upper right  

* Enter the `Account Name` field with an unique name ( Example: John Smith )

* Create a Squad, Team, Cohort, and Curriculum and assign them to the Account you are creating   
![image](https://user-images.githubusercontent.com/95701866/155062089-a5572222-c2df-47ea-8981-ba983c370c70.png)


* Click on the Account you created under the `Account Name` field [It's the one in blue text]  
![image](https://user-images.githubusercontent.com/95701866/155047779-20494b03-eaf6-4aa8-a8e2-888b5063a4b9.png)
 

* Create a new contact using the `New Contact` button  

* Make sure the `First Name` and `Last Name` fields match the `Account Name` you created earlier -> Input a working e-mail in `E-mail` field -> Save

* Click on the Contact under the bolded Contacts [It's the one in blue text and underlined]    
![image](https://user-images.githubusercontent.com/95701866/155047451-4d4e6dc4-eb0a-4736-9063-b4c4383a2ff8.png)

* Left click drop-down carrot that is on the upper right -> Enable `Customer User`  
![image](https://user-images.githubusercontent.com/95701866/155047592-f5485960-71b4-4432-b3af-9dc9f91821de.png)

* Under the `E-mail` field, input the same e-mail you inputted from creating the contact  

* Set User License as `Customer Community` -> Set Profile as `Customer Community User` 

* Add `Hero - Exam Page, Hero Hub, and Titans Page Permissions` to Selected Permission Sets  
![image](https://user-images.githubusercontent.com/95701866/155050830-2d603722-9309-40d7-bfc4-567d06a44a2e.png)

</details>

### Step 5. SETTING UP THE DIGITAL EXPERIENCE PART 2
 <details>
 <summary>Click to expand instructions!</summary>

* IF YOU DO NOT SEE HeroResultPage on the Theme layout component | TrialoftheTitansPackage\main\default -> \aura -> \HeroResultPage | DEPLOY THIS COMPONENT MANUALLY  

* Quick Find -> CSP Trusted Sites -> `New Trusted Site` -> `Trusted Site Name`: Discord | `Trusted Site Url`: https://cdn.discordapp.com -> Check all values in CSP Directives

* Add another trusted sites -> `New Trusted Site` -> `Trusted Site Name`: Rescloud | `Trusted Site Url`: https://res.cloudinary.com -> Check all values in CSP Directives
****
* Quick Find -> `Digit Experiences` -> `All Sites` -> `Builder` 

* Click the Gear on the upper left 
![image](https://user-images.githubusercontent.com/95701866/155053562-22536a97-4651-46c7-b929-36cb743e5388.png)
 -> `Theme` -> `Configure` -> `New Theme Layout` -> Example: `Theme Hub` as the Name | Select `HeroResultPage` as the Theme Layout Component  
![image](https://user-images.githubusercontent.com/95701866/155053295-d6980e36-4037-4ea4-ab95-b8965cdff764.png)

* Click the Gear near the `Home` title 
![image](https://user-images.githubusercontent.com/95701866/155053718-68c855aa-1a66-49a0-ae4d-f481d0a1a8b9.png)

* Go near Layout and Enable `Override the default theme layout for this page` and select the theme you named earlier
![image](https://user-images.githubusercontent.com/95701866/155053904-c9cb3e8a-0c03-48a6-99cc-1d2eca667df1.png)

* Click the Home Title on the upper left -> Click ` + New Page ` -> Standard Page -> New Blank Page -> 1 full-width column -> Enter `Name` as Titan Hub and `API Name` as Titan_Hub -> Drag the component named `titanHubPage`

* Click the Titan Hub on the upper left -> Click ` + New Page ` -> Standard Page -> New Blank Page -> 1 full-width column -> Enter `Name` as Exam Interview and `API Name` as Exam_Interview -> Drag the component named `lwcExamInterview`

</details>

### Step 6. TO LOGIN TO YOUR EXPERIENCE SITE
 <details>
 <summary>Click to expand instructions!</summary>

* Search `Contacts` in App Launcher on upper left ( the 3x3 dots )  

* Click on the Contact that you created in Step 4

* Click on the dropdown menu carrot and select `Login as Community User`

* Your experience site will load up as the logged in user

</details>

### Step 7. ENTER TEST DATA
 <details>
 <summary>Click to expand instructions!</summary>

* Read the deprecated iteration 6 for test data 

</details>

#  Previous Iterations
<details>

<summary>Click Me!</summary>

# Deprecated Iteration 9 Update

* Before Pushing to a scratch org create an experience cloud website. Then you can push all packages to org. DO NOT CHANGE PACKAGE ORDER.
* After push go to TrialoftheTitansPackage\aura\HeroResultPage.cmp and uncomment all the code present.
* Do it again at: TrialoftheTitansPackage\aura\PageContainer.cmp and uncomment the code between lines 44 to 50
* Re-push after doing so.

# Deprecated - Iteration 6 Update 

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

***
<details/>