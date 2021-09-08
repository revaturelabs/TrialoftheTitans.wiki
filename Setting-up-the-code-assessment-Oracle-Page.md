Step 1:

 - Follow directions in [Site setup](https://github.com/revaturelabs/TrialoftheTitans/wiki/Site-Setup)

Step 2:
 - Note must be done after directions in [Setting up Setting up the code assessment Trial of the Titans](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-the-code-assessment-Trial-Of-The-Titans-Page)
 - In a new fresh org for trainers
  - Install required unmanaged packages
  - Install code Assesment package  (Example package id  04t5e0000003FxU)
  - For admins only
   
 - Upload the file saved in the last setup page as a static resource
   - Name: TitanCalloutResource

   - Create new remote site
      
    - Name: (Example SalesforceUrlTOTT)
    - Url = url in saved file 
    - save and new
  
   - Create second remote site
    - Name (Example urlTOTT)
    - url = last url copied in last setup step
    - save

   - Create changes to package as desired to add more test and etc here (Not needed for ensuring that this works)

   - In `Packaging` `Package Manager`
    - Click New
    - Example Name `TOTTCodingAssesment`
  
    - Add `App`
     - `Code assessment`
     - Click add to Package

    - Add `Apex Class`
      - `HeroLoginApexControllerTest`
      - `HTTPMockFactory`
      - `TestUtil_Test`
      - `TitanCallouts_Tests`
    - (Add any other things to test with here  (Not needed for ensuring that this works))
    - Click add to Package
 	
    - Add remote sites
      - `SalesforceUrlTOTT`
      - `UrlTOTT`
    - Click add to Package

    - Click `Upload` to upload the package
      - Version name (example demo2)
      - Password (example abc1234)
      - Click `Upload`
      - Copy Installation URL example (https://login.salesforce.com/packaging/installPackage.apexp?p0=04t5e000000e4XF)
       - (Note if preferred just copy package id from the part after the p0= )
     