General site setup (done every time if you want access to all features)

  Step 1:

  - Follow directions in [Deployment Instructions](https://github.com/revaturelabs/TrialoftheTitans/wiki/Deployment-Instructions)

  Step 2: (Giving yourself appropriate permissions)

  - Assign `Core Admin Permissions`, `Hero - Admin Permissions`, `SystemAdmin - Exam Page Permissions`, and `SystemAdmin - TrainerHub` Permission sets to the system administrator.

  - Be sure to check page layouts to make sure the needed custom fields are added. By needed, meaning fields that are needed in order for certain aura components. The Accounts Page Layout is an example of one in need of adjustment (Record type, Squad, Cohort, Team, Curriculum, Cohort).

  Step 3: (Set up a Hero user)

  - Change role for System Administrator to the man.

  - In account page layout add `squad`, `Cohort`, `Team`, and `Curriculum`.

  - Create an account (with valid email just in case) and the above 4 fields filled out.

  - Create a contact with email that you can receive mail at

  - Top right drop down enable customer user.

  - Create the user
  - Give the Customer Community License

  - Assign permission sets

    - `Core Hero Permissions`

    - `Hero - Exam Page Permissions`

    - `Hero - Hero Hub Permissions`

    - `Hero - Titans Page Permissions`

    - Add Exam Results

Setting up the hero hub

  - Create digital experience site.

  - Select create `Build Your Own` (Not the LWR one).

  - In site builder
    - In settings on left
    - Go to Theme.
    - Configure.
    - Add new Theme Layout. 
    - Choose any name and select `PageContainer`.
  - In `Home` page click gear at the top of the page.
    - Under Layout select Override default theme layout for this page.
    - Select theme layout name from above.
  - Publish the site

Step 5: (Enabling community users to log into the site)

- In `Experience Builder`, go to `Administration`. (Click top top left of any page to reveal)

  - In members
    - Select to search for `All`
    - Add hero
    - Click save
    - Check email associated with hero contact for log in details

  Step 6: Setting up a titan ( to view in user hub)
    - Create a Curriculum
    - Create a Titan assigned to the curriculum
    - Create a series of exams and assign to the titan
  - If desired to show as completed create 
    - Create exam questions assigned to the titan
    - Create exam pool assignment 
    - Create Exam results assigned to the user
    - Create Hero answers

Setting up the Trainer hub

    - Add `active` to the cohort page layout
    - Create a Cohort
    - Assign Hero users to that Cohort (see step 1 to 3 of initial set up steps)
    - Add Assessments first. (called general assessments in trainer hub)
    - Then create Hero Assessments based on those general assessments.
    - For each Exam Result, there must be a Hero Answer
    - If there is even one Exam Result without a Hero Answer, the Current Cohort Average bar-graph will not appear.
    - Create QC interview 

(Optional) Setting up the default account (This is who is logged in when system administrator is logged in instead).
  
    - Add account `Gladius Maximus` (This is who it defaults to if logged in user isn't a hero)
    - Add squad to `Gladius Maximus` (With one of the 4 team names!)
    - Add Cohort to `Gladius Maximus`
    - Add Team to `Gladius Maximus`
    - Add Curriculum to `Gladius Maximus`
    - Add exam results to `Gladius Maximus` (could be more things required to be added, but that is last one I added that made it work)


