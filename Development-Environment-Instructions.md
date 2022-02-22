***
# Iteration X (New)

These steps of instructions **DOES NOT** use scratch orgs at all. Packages and components are deployed directly into the Salesforce Org
using Visual Studio Code and Salesforce Expansion Pack.  

_**READ BELOW in the previous iteration for development in scratch orgs**_

Step 1: Clone the repository by entering command below into your terminal, then open TrialoftheTitans in VS Code
- `git clone https://github.com/revaturelabs/TrialoftheTitans`  

OR

- Launch Visual Studio Code
- Open Source Control ( Ctrl + Shift + G | Command (or Cmd) ⌘ + Shift + G on Mac ) and Select `Clone Repository`
- Enter `https://github.com/revaturelabs/TrialoftheTitans`
- Create a new folder and select it
- Select `Open` when this pop extension shows up  
![open cloned repo](https://user-images.githubusercontent.com/95701866/155040637-fbdea1dd-2f5d-46df-a8c7-93df762f4202.PNG)

Step 2: Setup your DevHub

- Create a new playground from https://trailhead.salesforce.com/users/profiles/orgs

- Launch your created playground and reset its password   
![image](https://user-images.githubusercontent.com/95701866/155041469-dda5626e-f5a3-4892-8d5c-b8691cb63aa7.png)

- Click on the Gear on the upper right and select `Setup`  
![settingsinstruction](https://user-images.githubusercontent.com/95701866/155040771-cce864d1-d524-400e-aedb-2b0b7b2bf81d.PNG)

- Click on your profile picture on the upper right -> Select `Settings` -> Keep a note of your username ( This is what we will use to authorize the org in VS code )  
![username](https://user-images.githubusercontent.com/95701866/155041270-63f48c78-5cc7-4010-8157-1f9752742516.PNG)

- Enter 'Dev Hub' in the Quick Find Search box on the upper left  
![devhub instruction](https://user-images.githubusercontent.com/95701866/155040854-9677ffc8-670d-4ad1-bbf8-3fa25546d6fa.PNG)
 
- Enable Dev Hub and Unlocked and Second-Generation Managed Packages  
![enabledevhub2ndpackage](https://user-images.githubusercontent.com/95701866/155040908-97e0cde1-abd6-434d-bb43-c9f0505d8d70.PNG)

Step 3: Authorize your Dev Hub in Visual Studio Code

- In command pallet type ( CTRL + SHIFT + P on Windows | Command (or Cmd) ⌘ + Shift + P on Mac ): `SFDX: Authorize an Org`

- Select Project Default

- Enter an alias for your org ( ex: TrialofTitansOrg )

- Login using the username and password from Step 2

#  Previous Iterations
<details>

<summary>Click Me!</summary>

***

### <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" /> ITERATION 6 <img src="https://static.thenounproject.com/png/1974742-200.png" width="20" height="20" />

See a more detailed guide at: https://docs.google.com/document/d/1FoQx7h6-wO-UUqa7yi6nHHu4ZFGuxQplrg5rspJEpiA/edit?usp=sharing

Step 1: Clone the repository by entering command below into your terminal, then open TrialoftheTitans in VS Code
- `git clone https://github.com/revaturelabs/TrialoftheTitans` 

Step 2: Setup your DevHub and create a scratch org

- Open new playground

- Enable Dev Hub

- Enable Unlocked and Second-Generation Managed Packages

- If not recognized as SFDX project, in command pallet type: `SFDX: Create Project`

- In command pallet type: `SFDX: Authorize a Dev Hub`

- In command pallet type: `SFDX: Create a Default Scratch Org`

## Note: Not required unless developing a new package
- To start new package type in terminal `SFDX force:package:create -n Good_Name_Here -t Unlocked -r Same_Good_Name -d "Good Description Here"`

For additional information refer to: [Package Based Development](https://docs.google.com/document/d/1nh_T9_xULUlb5IMIECa_V2v6QleW8M7A8EoOpNAm904/edit)

Note: Before you push for the first time, make sure you have '**/profiles' and '**/layouts' in your '.forceignore'. This will ensure there are no errors, as the profiles reference objects that are not in its package. After the first initial push, comment it out: '#**/profiles #**/layouts', and then push one more time to get those profiles and layouts in your org. After that, it would be wise to comment them out again if needed so they are not overwritten needlessly. 

Step 3:  Back in VS Code, run the following command:

- `sfdx force:source:push -f`


--- note the following is from iteration <5. You shouldn't run into this issue. 
--- added by Iteration 6

If you receive the error:

![](2021-09-23-11-08-08.png)

Change all occurrences of \ to /

- `sfdx force:source:push --forceoverwrite`

***
<details/>