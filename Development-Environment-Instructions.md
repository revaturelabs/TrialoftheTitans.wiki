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