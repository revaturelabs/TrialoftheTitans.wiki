# Iteration XI
# Links to Sections

[Branch & Dev Hub Setup](#repobranch--dev-hub-setup) <br>
[Salesforce Settings/Setup](#salesforce-user-setup) <br>
[Package Installation/Deployment](#salesforce-package-deploymentinstallation) <br>
[Community Site Setup](#community-site-setup) <br>
[Test Data Creation](#data-factorytest-data-creation) <br>
[Creation & Versioning of NEW Package](#creation-and-versioning-of-new-package) <br>

Click here for [Previous Iteration’s] Documentation <-- Create a link to the previous iteration section if Possible

## Repo/Branch & Dev Hub Setup:

The below instructions will help you to set your Salesforce Org up to deploy the packages and components directly into your Salesforce Org using Visual Studio Code and the Salesforce Expansion Pack.
<details>
   <summary>Click To Expand Branch Setup Instructions</summary>
<br>

### Step 1: Clone the Trial of the Titans Repo
   <strong> a) Launch Visual Studio Code</strong><br>
   
   <strong> b) Open Source Control ( Ctrl + Shift + G | Command (or Cmd) ⌘ + Shift + G on Mac ) and Select Clone Repository</strong><br>
   
   <strong> c) Enter "https://github.com/revaturelabs/TrialoftheTitans" (sans quotes)</strong><br>
   
   <strong> d) Create a new folder and select it</strong><br>
                                           
   <strong> e) Select Open when this pop extension shows up</strong><br>
   ![open cloned repo](https://user-images.githubusercontent.com/95701866/155040637-fbdea1dd-2f5d-46df-a8c7-93df762f4202.PNG)
        
### Step 2: Set up your Dev Hub
   <strong>a) Create a new Playground at [Salesforce Trailhead](https://trailhead.salesforce.com/users/profiles/orgs)</strong><br>

   <strong> b) Launch your created Playground and reset the password by clicking the "Get Your Login Credentials" tab.</strong><br>
   ![GetCreds](https://user-images.githubusercontent.com/18347294/159032422-ad0f8a96-f9ee-4bab-b932-6a0462e8f0c8.JPG) <br><br>
   
   Make note of your username as this is important in the following steps.</strong><br>
   ![logincreds](https://user-images.githubusercontent.com/18347294/159033960-e671b4ab-ac7f-4f89-9941-e254a0d6d19b.JPG)

   <strong >c) Now click the Reset My Password button.</strong><br>
   ![ResetPassword](https://user-images.githubusercontent.com/18347294/159033085-1a155ab7-dda5-4680-b93d-d59698676d0e.JPG)

   <strong> d) Navigate to Setup and search dev hub in the Quick search</strong><br>
   ![SetUp](https://user-images.githubusercontent.com/18347294/159035233-fa7d0bc6-26ff-4f22-a175-47f79f36e2ae.JPG)<br>
   ![DevHub](https://user-images.githubusercontent.com/18347294/159035252-411100c4-7198-4cf0-96e2-a29a1ad8c369.JPG)

   <strong> e) Enable Dev Hub and Unlocked and Second-Generation Managed Packages</strong><br>
   ![EnableToggle](https://user-images.githubusercontent.com/18347294/159035407-fe5c04dc-d645-425e-96bc-8f88fa8f4fd9.JPG)<br>
   ![ToggleEnable](https://user-images.githubusercontent.com/18347294/159035441-a3056020-df6d-42b6-8979-3ece3e2b0047.JPG)
    
### Step 3: Authorize your Dev Hub in Visual Studio Code
   <strong> a) In the command pallet</strong> (CTRL + SHIFT + P on Windows | Command (or CMD) ⌘ + Shift + P on Mac):  <strong>SFDX: Authorize Dev Hub</strong><br>
   
   <strong> b) Select Project Default</strong><br>
   
   <strong> c) Enter an Alias for your org (ex: ToTT or TrialofTitans)</strong><br>
   
   <strong> d)Login using the username and password from [Step 2](#step-2-set-up-your-dev-hub).</strong><br>
   ![Login](https://user-images.githubusercontent.com/18347294/159036068-3de51080-eece-421c-9502-196454b8eb79.JPG)

   <strong> e) Open a new terminal in VS Code</strong> (CTRL + SHIFT + ` on Windows | CTRL + ` on Mac)<br>
   
   <strong> f) Set your default username using the CLI Command:</strong><br>
      `sfdx config:set defaultdevhubusername=Username@something-animal-og5h.com`

</details>

## Salesforce Package Deployment/Installation:
The below instructions will help you in installing the TrialOfTheTitans base package, and all other Iteration’s work henceforth. You will be installing a base package, manually deploying 4 folders (Package creation was not done correctly, this is the workaround). Then you will install Iteration XI’s unlocked package last. Then install the DataFactory unlocked package, and you’ll then be able to set Salesforce up with required settings.
<details>
   <summary>Click To Expand TotT Installation Instructions</summary>
<br>
   
### Step 1: Install the Trial of the Titans Package: <br>
* In the command pallet (CTRL + SHIFT + P on Windows | Command (or CMD) ⌘ + Shift + P on Mac): >SFDX: Install Package
* Paste this line into the command pallet when it asks for the 04t code: 04t5f000000GsMdAAK
* Let this run to install the package.
* Alternatively you can use the CLI by opening a terminal and running the code:<br>
   `sfdx force:package:install --package "TrialOfTheTitansPackage@0.1.0-5"`<br><br>
![NewTerminal](https://user-images.githubusercontent.com/18347294/159354494-b553854c-6b4c-40cc-ab81-a89e65e461e6.JPG) 

### Step 2: Deploy the First Manifest:<br>
* Look in the manifest folder and right click the file `Iteration-XI-DeployFirst.xml` then click `SFDX: Deploy Source in Manifest to Org.`<br><br>
![Deploy](https://user-images.githubusercontent.com/18347294/159355005-053e7bd5-c919-493f-968c-1ef1cb8c57be.JPG)<br>

### Step 3: Deploy Both Hubs Simultaneously:<br>
* Collapse the Manifest folder.
* CTRL+ Click TitHubPackage and HeroHubPackage. 
* Right click one of the two packages and click SFDX: Deploy Source to Org.<br><br>
![DeployCapture](https://user-images.githubusercontent.com/18347294/159355772-933843bd-3a79-4af5-87f1-d38a3098d75a.JPG)<br>

### Step 4: Deploy Final Manifests and Package:<br>
* Return to the Manifest folder and right click and deploy each one of these files in order, one at a time:<br>
   a) Iteration-XI-DeploySecond.xml<br>
   b) Right click + Deploy Source to Org on the ExamInterviewPackage folder.
   b) Iteration-XI-DeployThird.xml<br>
   
### Step 4.5: Salesforce User Setup:
   Head to the [Salesforce User Setup](#salesforce-user-setup) and complete those steps before trying Step 5. <br>
   
### Step 5: Deploy Final Manifest:<br>
   a) Iteration-XI-LastDeploy-DataFactory.xml<br>

### Step 6: Install PortfolioPackage:<br>
* Install the PortfolioPackage by opening the integrated terminal and running this command:

    `sfdx force:package:install --package "PortfolioPackage@0.1.0-1"`

### Step 7: Install EmployerPartnerPackage:<br>
* Install the EmployerPartnerPackage by opening the integrated terminal and running this command:

    `sfdx force:package:install --package "EmployerPartnerPackage@0.1.0-1"`

   
</details>

## Salesforce User Setup:
The below instructions will help you in setting up Salesforce, changing required settings. You will create a (blank) Digital Experience/Community Site, create a ‘Hero’ Profile, create a ‘TitanTrainer’ profile, set a User Role to your System Administrator, Set a couple CSP Trusted Sites, and a couple other small settings changes.
<details>
   <summary>Click To Expand Salesforce Instructions</summary><br>

### Step 1: Create Titan Trainer profile <br>
* In the setup section of your Salesforce Dev Hub navigate to Users>Profiles. <br>
![ProfilesCapture](https://user-images.githubusercontent.com/18347294/159357278-76a0c2a6-2ed6-4780-9456-ab4fe03630dc.JPG)<br>

* Navigate to the “Standard User” profile either by clicking the Next button at the bottom or by filtering S.<br>
![ProfilesCapture](https://user-images.githubusercontent.com/18347294/159359047-be33cd4b-bbc2-4565-8d16-727a53e3f881.JPG)<br>

* Once the "Standard User" profile has been found click on "Clone".<br>
![CloneCapture](https://user-images.githubusercontent.com/18347294/159359382-42107acc-9b21-4437-8128-66622403ac70.JPG)<br>
   
* For the profile name, use “TitanTrainer” explicitly, no space between.
![TTrainerCapture](https://user-images.githubusercontent.com/18347294/160421834-4a02e626-f1ce-4a0b-b23f-20dbee2aa010.JPG)

* At the top of the next page, locate the “Enabled Apex Class Access” hyperlink, and click on it. <br>
![TTrainerCapture](https://user-images.githubusercontent.com/18347294/160423120-cf569b8d-f0af-4665-98c4-4685534414e3.JPG)

* Click the Edit button. 

* Select all classes located inside of the left box, and move them to the right box. Hit Save. 
![TTrainerCapture](https://user-images.githubusercontent.com/18347294/160423481-c2303725-f3fe-46e4-90aa-01c7d9522ea7.JPG)

* Select Edit on the profile main section.<br>
![TTrainer1Capture](https://user-images.githubusercontent.com/18347294/160423915-6183d2d6-ddd1-4014-9808-c9af284f16da.JPG)
   
* Scroll down to the Custom Objects Tabs section and change all of the tabs from "Tab Hidden" to "Default On."<br>
![tabsCapture](https://user-images.githubusercontent.com/18347294/160479549-3d190868-6a53-47dc-8c03-f1770233dc3b.JPG)
   
* Scroll down to the “Standard Object Permissions” section, and ensure Account and Contact are listed as Read/Create/Edit/Delete permissions. <BR>
![AccountCRUDCapture](https://user-images.githubusercontent.com/18347294/160424298-4b6fa659-1391-43b4-9601-208dbbd9ce69.JPG)<br>
![ContactsCapture](https://user-images.githubusercontent.com/18347294/160424440-a5c94e62-27c8-45e7-979c-ad0539720f77.JPG)<br>

* Scroll further to the Custom Object Permissions set. 
   
* Make sure every single Custom Object has Read permission at a minimum. You may want to give full CRUD access, but that’s at your discretion. (These 2 profiles are not heavily referenced, except in Test classes.) <br>
![CustomObjCapture](https://user-images.githubusercontent.com/18347294/160424860-39d2516e-735f-4e96-bee3-52bf59a2e274.JPG)
   
* Click Save.
   
### Step 2: Create Hero profile <br>

* In the Users>Profiles page once more, locate the “Customer Community User” profile. 

* Select Clone

* Name your new profile “Hero”

* In the same way as with the TitanTrainer profile, enable all custom Apex Classes, and give (minimum) Read access to Account and Contact Objects. 

<strong>You will need to return to this profile after setting up Experience Site to apply CRUD permissions to Custom Objects</strong>

### Step 3: Set SysAdmin to have Role ‘The Man’: <br>
   
* In Setup, navigate to Users and click Users <br>
![UsersCapture](https://user-images.githubusercontent.com/18347294/160426695-32ffe990-f30a-4f73-a5d0-c7a62365f0d0.JPG)
   
* Locate your User with the System Administrator profile, and click Edit. <br>
![SysAdminCapture](https://user-images.githubusercontent.com/18347294/160426880-e8a2bf91-c9ed-4a56-8770-550b1e70fcec.JPG)
   
* In the top right-hand corner, select the Role dropdown, alphabetically locate ‘The Man’, and set the role to that.<br>
![TheManCapture](https://user-images.githubusercontent.com/18347294/160427142-6d8e239f-a6ea-4a1d-b276-ea3bea3e1755.JPG)
   
* Click Save. <br>

### Step 4: Add CSP Trusted Sites: <br>
   
* In the main Setup page, navigable to via the “Home” button, use the “Search Setup” bar at the top, and type in “CSP Trusted Sites”. Click on the one option that shows up.<br>
![CSPCapture](https://user-images.githubusercontent.com/18347294/160432712-cdd83a47-f0df-47f7-b190-d62ad2c984fc.JPG)

* At the top of the middle section, click on the New Trusted Site button.<br>
![NewTrustedCapture](https://user-images.githubusercontent.com/18347294/160433074-e27cef50-8077-4ad3-a751-a5f6d97cf81e.JPG)

* For the Name, use Discord, then paste this https://cdn.discordapp.com into the URL box. Under the CSP Directives, toggle all ON. Select Save & New. <br>
![SaveCapture](https://user-images.githubusercontent.com/18347294/160433271-81d6de27-8d1a-4d15-80c2-edf4a65e0ccd.JPG)
![NewSaveCapture](https://user-images.githubusercontent.com/18347294/160433426-482981d2-698e-46f7-97ab-fe1056ac8d8f.JPG)

* Repeat Step 4 using ‘Cloudinary’ as the name, and https://res.cloudinary.com as the URL. Select Save.
   
### Step 5: Enable And Create a Blank Digital Experience Site
   
* Navigate to Setup and use the Quick Find bar a the top left to find "Digital Experience". Click on "Settings." If you already see more options then please continue to follow the steps to make sure your digital site has been properly setup. <br>
![DigitalCapture](https://user-images.githubusercontent.com/18347294/160440432-626535aa-16a5-499d-a621-6ad35f5fc57d.JPG)
   
* You should see a single checkbox “Enable Digital Experiences”. 
   
* Toggle On. 
   
* Then create a domain name. It will need to be world-wide unique. But make sure it’s Titan related. Our go to was “TotTitans” and then roughly five(5) random numbers afterwards. Click Save. <br>
   
* On the settings page scroll down to the "Role and User Settings" section and make sure the checkbox for "Allow using standard external profiles for self-registration, user creation, and login" has been checked. Click Save.
![SettingsCapture](https://user-images.githubusercontent.com/18347294/160440988-aba087e8-7cf9-4fe1-a39a-0c2fa4dda99a.JPG)
   
* Click "All Sites" in "Quick Find" navigation.<br>
![NavCapture](https://user-images.githubusercontent.com/18347294/160441374-791b1e9f-fe8c-414f-9ec7-bf86eb20880a.JPG)
   
* In the middle, towards the top, select New. This step may take awhile to load, be patient as clicking New too fast will force you to refresh and try again.<br>
![NewCapture](https://user-images.githubusercontent.com/18347294/160441570-f9fd2d96-736d-465c-946c-ebac149a69da.JPG)

* On the template selector page you’ve been brought to, scroll down to the template called “Build Your Own (Aura)”. <br>
![BuildCapture](https://user-images.githubusercontent.com/18347294/160441776-4b1a9de3-3161-439b-8738-67c6eaf68589.JPG)
   
* Click on the ‘Get Started’ button. Name this site “Trial Of The Titans”, with spaces. Click Create, and then wait for the next page to be brought up before moving on. <br>
![NewPageCapture](https://user-images.githubusercontent.com/18347294/160441878-e6168abe-d7f5-4356-a357-ec23f8e4874d.JPG)
 
* Click on the “Administration” button.<br>
![AdminCapture](https://user-images.githubusercontent.com/18347294/160442159-dda11508-aa89-4509-8d79-b7180076d2af.JPG)

* On the left-hand side, click "Members".

* Under the Select Profiles section, use the Search: dropdown and change it from “Internal” to “Customer”. 

* In the left box, locate the “Hero” profile, and add it to the right box. Scroll down and hit Save.<br>
<img width="1070" alt="Adding Hero to Members" src="https://user-images.githubusercontent.com/94094697/161161984-2f82fb73-1152-4ef1-9536-d98cebcb1491.png">

* On the left-hand side, click “Login & Registration." Scroll to the bottom where you will find a Checkbox labeled “Allow customers and partners to self-register”. Toggle this ON.<br>
   
* Under the section the Checkbox opened up, locate the Profile drop down menu, select the “Hero”, and then hit Save at the bottom. (Do NOT assign an Account)<br>
<img width="807" alt="Selecting Hero profile in Login & Registration" src="https://user-images.githubusercontent.com/94094697/161162359-e40bd385-5a43-42b8-aa37-b46eea87c491.png">
   
* Make sure to return to the Hero Profile to edit, and set every single Custom Object to Read permission at a minimum. Here are our suggested settings:

<img width="1201" alt="Hero profile Custom Object permissions" src="https://user-images.githubusercontent.com/94094697/161161663-628b6c5c-660e-4556-9626-399e5696eadf.png">


* **Make sure to return to Steps 5 and 6 of the [Deployment section](https://github.com/revaturelabs/TrialoftheTitans/wiki/Iteration-XI-Setup-Instructions#salesforce-package-deploymentinstallation) and deploy the last manifest and install PortfolioPackage before proceeding further.**


</details>

## Community Site Setup:
The below instructions will help you in setting up and creating a Community Site. You should have already created a blank site in the [Salesforce User Setup](#salesforce-user-setup) section of instructions. You will set up the Theme Layout for the base page/Landing, then you will set up Three(3) pages. One for the Titan Hub, one for the Exam Interview Page, and then one for the Portfolio page.
<details>
   <summary>Click To Expand Community Site Instructions</summary><br>
   
### Step 1: Setting up a Theme and Hero Result Page: <br>

* Go ahead and remove the template component that comes with a brand new site. It starts with "Let's get started!" You won't be needing this.
   
* Locate the gear icon on the left hand side at the bottom of the menu and click it. This is the settings menu for the whole site.

* Now click Theme and then Configure.
   
* Click "New Theme Layout" <br>
![ThemeCapture](https://user-images.githubusercontent.com/18347294/160461486-6aa050bc-7828-48e7-92d1-9a98e3d84f67.JPG)<br>

* Create your theme name. It can be whatever you like but try to keep it inline with the project.<br>
![NameCapture](https://user-images.githubusercontent.com/18347294/160461753-e6e6d14f-29bf-4301-b46e-14f00c25ad6f.JPG)<br>

* Change the Layout to HeroResultPage.
   
* Click Save
   
* Click on the gear icon located in the Home tab at the top of the page.<br>
![HomeCapture](https://user-images.githubusercontent.com/18347294/160462964-3cf48827-2caf-4021-bfc1-15c67802197c.JPG)
   
* Scroll to the bottom of the menu on the right and locate the "Override the default theme layout for this page." checkbox and make sure it is checked.
   
* In the Theme Layout box that appears change the layout to the Titan Theme (or whatever you named it in the previous steps.) <br>
![OverrideCapture](https://user-images.githubusercontent.com/18347294/160463461-25e6d9a8-591a-4aaa-8342-90f23e06912b.JPG)
   
### Step 2: Create the Titan Hub Page: <br>
   
* Click the Home Tab and then click "+ New Page" at the bottom.<br>
![NewPageCapture](https://user-images.githubusercontent.com/18347294/160464718-07fef448-58c5-41a1-ac5e-ead8636bfba5.JPG)
   
* In the option box that pops up choose "Standar Page," then "+ New Blank Page," then "1 full-width column" under Current Layouts.

* Click Next.
   
* Enter the name as Titan Hub and the API name as Titan_Hub.<br>
![TitanHubCapture](https://user-images.githubusercontent.com/18347294/160465221-641bb354-d00c-4efa-b6d1-47639029ced7.JPG)

* Click Create.
   
* In the components tab on the left hand side use the quick search with the term titan. Find the titanHubPage custom component and drag this component to the content block on your page. <br>
![TitanHubPageCapture](https://user-images.githubusercontent.com/18347294/160465767-cc7bb9a3-03c2-43df-89a8-93feb18389a7.JPG)<br>
   
### Step 3: Create the Exam Interview Page: <br>
   
* Follow the same steps as above until you get to where you name your page. Here you will use Exam Interview and Exam_Interview as the name and API name for the page.
   
* When you search for the custom component you will use the search term lwcExamInterview. 
   
* Drag this component to your page.

### Step 4: Create Portfolio Page: <br>

* Follow the same steps as above to create a new Blank single full-length-column Page. Here you will use "Portfolio" as the name and API name for the page.

* Open Components, and search for 'app'. Drag the lone result from Custom Components into the Content section of the page
   
* Click publish at the top right hand side of the page. Click Publish again in the modal that appears.
   
* You have now created your digital experiences site!
   
* Proceed to the next section to set up a user for the site. If you have not created the appropriate profiles yet please return to the Salesforce User Setup section and do so at this time.<br>

### Step 4:
Create the Exam Interview Page:

</details>

## Test User/Account/Contact:
The below instructions will help you in setting up and creating a Test User for your Community Site. This is explicitly an <strong><em>optional</em></strong> step, just to make sure you’ve followed all previous instructions before you continue. It is still <strong><em>Highly Recommended</em></strong>.
<details>
   <summary>Click To Expand Test User Instructions</summary><br>

### Step 1: Add the appropriate fields to the Account Page Object:<br>
   
* Navigate to the Account object in Setup.
   
* Click on Page Layout, and then Account Page Layout.
   
* Add these four fields to the page layout. <br>
   a) Cohort <br>
   b) Curriculum <br>
   c) Team <br>
   d) Squad <br>
   
* Click Save.
   
### Step 2: Create a new Account and Contact:<br>
   
* Use the App Launcher and go to Account
   
* Click New.
   
* Add a first name and last name on the account and choose a Squad, Cohort, Curriculum, and Team.
   
* Click New on Contact on the Related tab.
   
* Create a contact based on the account you just created.
   
* Now using the dropdown on the far right click Enable Community User.
   
* When the page loads add a working email and make sure their username and nickname are globally unique.
   
* Change the License to Customer Community
   
* Change the Profile to Hero
   
* Click Save.
   
* Back on the Contact page use the dropdown to Login to Community User Site
   
* You should now see a fully populated Trial of the Titans site as the user!
   
</details>

## Data Factory/Test Data Creation:
The below instructions will help you in using the Data Factory to create mock/test data for you to develop/work with. DO! NOT! PUT! NEW! FACTORY CLASSES HERE! It’s an unlocked, and versioned package. You will be unable to edit the versioning, and you can (and will) break it for future iterations if you mess with it too much. You will want a Data Factory of your own, but [DO IT IN YOUR OWN UNLOCKED PACKAGE](#if-you-forget-to-version-your-package-the-next-team-will-have-to-force-deploy-your-package-instead-of-being-able-to-simply-install-it). (See [Instructions](#creation-and-versioning-of-new-package) on making unlocked packages)
<details>
   <summary>Click To Expand Data Factory Instructions</summary>
<br>
   
   ### Step 1: Delete Playground Data
   After you have completed org setup and are ready to create test data your first priority should be to delete the data that comes pre-generated in the org.
   Using whichever tool your prefer delete any data that will not be needed. This would be records such as opportunity records, etc.<br>
   We recommend to run Data-Loader for Opportunity records and case records and then run the following command to delete all other data: <br> 
   `ApexDataFactory.DeleteSampleData();`
   
   
   ### Step 2: Run the Command
   Navigate to the Dev Console.<br>
   ![DevConsole](https://user-images.githubusercontent.com/18347294/159077275-23e173b7-a039-47a6-a401-c9fe58226054.JPG)<br>

   From here you will need to open an Execute Anonymous Window.<br>
   ![ExecuteAnon](https://user-images.githubusercontent.com/18347294/159077347-c7cb7694-7d5a-4109-832c-3ec4e790fdb0.jpg)<br>
   
   Paste the below code into the window.<br>
   `ApexDataFactory.GenerateData();`<br><br>
   
   This will generate test data that will allow you to see the site in a functional manner.<br>
   If you need to delete all test data then please use the code below.<br>
   `ApexDataFactory.DeleteSampleData();`
   
   ### Step 3: Doublecheck your Work
   You will want to make sure that you have actually generated the data so be sure to navigate to the Exam Object.<br>
   ![ExamSearch](https://user-images.githubusercontent.com/18347294/159077713-4c37d9ae-bc71-476d-aae2-3b23345d0b22.JPG)<br>
   
   You will need to click the blue link to proceed to Salesforce Classic as this object is legacy.<br>
   ![SalesforceClassic](https://user-images.githubusercontent.com/18347294/159078043-b22664f3-fcee-43aa-a131-03d2492057bc.JPG)<br>
  
   And as long as you see exams there you know the Data Factory has worked.<br>
   ![DataLoaded](https://user-images.githubusercontent.com/18347294/159078097-3577001e-ebe0-423d-aa9b-7234dca745fb.JPG)

   
</details>

## Creation And Versioning of NEW Package:
Please follow the steps in Installation Instructions to fully deploy what is currently available for use in the Trial of the Titans Development - [Install Instructions](#salesforce-package-deploymentinstallation)
    
The below instructions will help you in developing a new package. 
<details>
   <summary>Click To Expand Package Creation Instructions</summary>
<br>


After you have successfully deployed the current contents to an org you can begin work on your own package with a scratch org.<br>
<strong>MAKE ONLY ONE PERSON THE DEV HUB OWNER WHO WILL MAKE A PACKAGE AND UPDATE.</strong><br>
Remember, as of Spring 22, best practices are that any development done towards a new package should be done within a scratch org so that you can fix any discrepancies before pushing to your Dev Hub.

### Step 1: Authorize a scratch org
   In VS Code use the command pallet (CTRL + SHIFT + P on Windows | Command (or CMD) ⌘ + Shift + P on Mac) : SFDX: Create a Default Scratch Org...<br><br>
   If you get an error that there is no dev hub information then please return to [Step 3](#step-3-authorize-your-dev-hub-in-visual-studio-code) above and set your default username. If the link to Step 3 doesn't work use the <a href="#top">Back to Top</a> link to return to the top and expand the Repo/Branch & Dev Hub Setup section. 
    
### Step 2: Create Package
   Using the CLI you can create a new package with the command<br>`sfdx force:package:create --name "YourPackageName" --packagetype Unlocked -r YourPackageName`<br><br>
   <strong>*The package in quotes is the actual name of your package. The package name at the end of the command is the directory.</strong>
    
### Step 3: Note Dependencies
   Develop your package taking note of any needed dependencies of other packages.

### Step 4: Deploy Package
   Once you have your package developed and ready to deploy to other users you can create a version of the package so that future iterations may simply use the install command.<br><br>
    *Remember, as of Spring '22, your package cannot be versioned by another iteration as they will not have access to the dev hub that you are currently using.<br><br>
    *This will lead to further delays that could hinder the next iteration's attempt at creating content as it may inadvertently create conflicts or issues when trying to "force:deploy" an unversioned package.<br><br>
    *Use `sfdx force:package:version:create -x -p "PackageName" -w 10 -v DefaultDevHubName` to create a new version of your package that can then be installed.
    
  #  !!!
  #  IF YOU FORGET TO VERSION YOUR PACKAGE THE NEXT TEAM WILL HAVE TO FORCE DEPLOY YOUR PACKAGE INSTEAD OF BEING ABLE TO SIMPLY INSTALL IT!!!
  #  !!!
    
### Step 5: 
Test your package by trying to install it, along with the rest of the packages, onto a clean Playground Dev Hub. (Your New Package LAST) This will allow you to catch any issues that may crop up.

</details>

The below instructions will help you in updating and versioning your package if you need to

<details>
   <summary>Click To Expand Versioning Instructions</summary><br>
   
   So, you've successfully created a versioned unlocked package? Congratulations!<br><br>
   
   If you need to create another version of your package that includes any changes made, to version 0.1.0-1 for instance, you can run the same version command that you used to create the -1 version of your package. This will create a -2 version that will include any and all changes made. Just make sure that your changes are all within your package.<br><br>
   If you've made changes within other packages or have made changes to objects within other packages those changes will not be included when you create and version your iteration's package. So make sure that you have taken note of these changes and include them in any instructions that you leave for the next iteration.<br><br>
   Remember, you should be doing all work that involves your new package within "Iteration ** Package," or whatever you name it. This will ensure that whatever changes you have made will properly install onto an org. Failure to keep all changes within your package, without proper documentation of said changes, will cause delays to following iterations in their attempts to install and create their contributions to this project.
   
   
</details>



Good luck!!

<p align="right">(<a href="#top">To Top of Page</a>)</p>
