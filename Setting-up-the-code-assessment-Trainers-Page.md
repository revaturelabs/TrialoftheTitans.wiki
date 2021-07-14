Step 1:

 - Follow directions in [Site setup](https://github.com/revaturelabs/TrialoftheTitans/wiki/Site-Setup)

Step 2:
 - Note must be done after directions in [Setting up Setting up the code assessment Trial of the Titans](https://github.com/revaturelabs/TrialoftheTitans/wiki/Setting-up-the-code-assessment-Trial-Of-The-Titans-Page)
 - For trainers
 - In org that the trainer holds (Cannot be a scratch org)
   - Install code Assesment package  (Example package id  04t5e0000003FxU)
   - For admins only
 - In developer console
   - In Titan Callouts
     - Line 11 ClientId = Consumer key (Example 3MVG98RqVesxRgQ4xmwdKHqEpPwavMpbMNBmDTS5Lqx...)
     - Line 12 url = site url example (https://sandbox-ability-agility-36642-dev-ed-17a635bfc7f.cs18.force.com)
   - line 31 change second argument in Auth.JWS to Certificate name in Trial of Titans organization (example Auth.JWS jws = new Auth.JWS(jwt, 'tottcert');)
    - Temp (Not sure package has been updated with change
      - if line 32 does not look examcly like: String tokenEndpoint = url + '/services/oauth2/token';
      - change it

      - Line 50 Set endpoint = url from notepad + '/services/apexrest/code-assessment/results' (should end in salesforce.com) (Example https://ability-agility-36642-dev-ed.cs18.my.salesforce.com/services/apexrest/code-assessment/results);
    
    - else (if temp isn't there do this instead
    
    - Line 13 change SalesforceUrl = url form notepad (should end with salesforce.com)

    - Line ?? Change cron expression to date that you want it to be graded

   - Create new remote site
      
    - Name: (Example SalesforceUrlTOTT)
    - Url = site url example (https://sandbox-ability-agility-36642-dev-ed-17a635bfc7f.cs18.force.com) (Got from site url) 
    - save and new
  
   - Create second remote site
    - Name (Example urlTOTT)
    - url is https://ability-agility-36642-dev-ed.lightning.force.com/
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
     