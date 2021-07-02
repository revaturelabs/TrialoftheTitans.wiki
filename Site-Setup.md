Step 1:

- Follow directions in [Deployment Instructions](https://github.com/revaturelabs/TrialoftheTitans/wiki/Deployment-Instructions)

Step 2: (Giving yourself appropriate permissions)

- Assign `Core Admin Permissions`, `Hero - Admin Permissions`, `SystemAdmin - Exam Page Permissions`, and `SystemAdmin - TrainerHub` Permission sets to the system administrator.

- Be sure to check page layouts to make sure the needed custom fields are added. By needed, meaning fields that are needed in order for certain aura components. The Accounts Page Layout is an example of one in need of adjustment (record type, curriculum, cohort).

Step 3: (Set up a Hero user)

- Change role for system administrator to the man

- Create an account (with valid email just in case).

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

Step 4: (Setting up the site)

- Create digital experience site.

- Select create your own lightning app.

- In site builder
  - In settings on left
  - Go to Theme.
  - Configure.
  - Add new Theme Layout. 
  - Choose any name and select `PageContainer`.
- In page that will have the hub click gear at the top of the page.
  - Under Layout select Override default theme layout for this page.
  - Select theme layout name from above.

Step 5: (Enabling community users to log into the site)

- In digital experience site, site administration.

  - In members
  
    - Select all

    - Add hero

    - Click save

   - Check email associated with hero contact for log in details

- (Optional) Setting up a titan ( to view in user hub)
  - Create a Curriculum
  - Create a Titan assigned to the curriculum
  - Create a series of exams and assign to the titan
- If desired to show as completed create 
  - Create exam questions assigned to the titan
  - Create exam pool assignment 
  - Create Exam results assigned to the user
  - Create Hero answers

- (Optional) Add account `Gladius Maximus` (This is who it defaults to if logged in user isn't a hero)
  - Add squad to `Gladius Maximus` (with one of the 4 team names?)
  - Add Cohort to `Gladius Maximus`
  - Add Team to `Gladius Maximus`
  - Add Curriculum to `Gladius Maximus`
  - Add exam results to `Gladius Maximus` (could be more things required to be added, but that is last one I added that made it work)


