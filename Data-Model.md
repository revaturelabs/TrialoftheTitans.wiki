# Iteration X Data Model & ERD Updates
* The Trial of the Titans ERD has been updated based on the data model found in the current iteration's schema builder.
* For convenience, we divided the ERD into six different parts (Exam, Titan Core, Certification, Mock Interview, QC, and Project & Portfolio).
* Objects with light green color indicate overlap between ERDs.
* The User object is part of the data model and has relevant relationships with objects in the Project & Portfolio and Mock Interview ERDs which are displayed.
* The User object can have relationships with every single object in every ERD, most of these relationships were omitted from Iteration X ERDs for display purposes.
* As per Iteration X project team and the data model team, we decided not to alter the data model because it met the requirements of the project.

![Exam ERD](https://github.com/revaturelabs/TrialoftheTitans/blob/main/Data%20Model/updatedExamERDImage.PNG)

![Titan Core ERD](https://user-images.githubusercontent.com/95704756/154521553-b8120193-430f-4840-9581-c408cb3c7a7f.jpg)

![Certification ERD](https://user-images.githubusercontent.com/95704756/155032235-6457946c-934b-4e93-8d38-6a994189baef.jpg)

![Mock Interview ERD](https://user-images.githubusercontent.com/95704756/155032280-fcccec7a-d767-440d-aa0a-9e2b67fd5cf6.jpg)

![QC ERD](https://user-images.githubusercontent.com/95704756/154521670-7abbee80-c596-42a9-970c-59ae58303b6d.jpg)

![Project Portfolio ERD](https://user-images.githubusercontent.com/95704756/155032326-856b0d5e-253f-4379-ac59-2e9d3d3823f7.png)

# Iteration XI Portfolio Data Model & ERD 

Why SO many lookups to the User Object?
* This is how you tell which field belongs to which user so you dont pull things that dont belong to the logged in user.

![Iteration XI Portfolio ERD](https://i.imgur.com/cC50nua.png)

# Iteration XII Data Model & ERD Updates


