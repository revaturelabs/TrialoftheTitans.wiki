Step 1:

 - Follow directions in [Site setup](https://github.com/revaturelabs/TrialoftheTitans/wiki/Site-Setup)

Step 2:
 - In Trial of the Titans scratch org
 - Install unmanged package
 - Temp (should have done that already in site setup)
 - open scratch org
   - change end of url to .com/packaging/installPackage.apexp?p0=04t5e0000003FxU
   - for admin only
   - check for app 
 - end Temp

 - Apply permissions to hero profile 
   - Apex REST Services
   - API Enabled	
   - Save

 - In Enable Apex Class Access 
   - add TrialOFTheTitansAPI

 - In `Certificate and Key Management`
   - Create self signed Certificate
     - Example name: TOTTcert
     - Download the Certificate

   - Export Certificates
     - Click `Expert to Keystore`
     - Fill in password: (Example abc123)
     - Download that keystore

 - In `Apps` `App Manager`
   - Create `New Connected App` (button in top right)
   - Connected app name for (example CodeAssesment)
   - Add Contact Email (example me@gmail.com)

   - Check `Enable OAuth Settings`
     - Callback url =  `http://localhost:1717/OauthRedirect`
     - Check `Use `digital signatures`
       - Choose the cert you downloaded earlier from Trial of the Titans org (example TOTTcert)
     - Selected OAuth Scopes 
       - `Access and manage your data (api)`
       - `Preform request on your behalf at any time (refresh_token, offline_access)`
       - `Provide access to your data via the web (web)`
     - Click `Save`
     - Click `Continue`

     - Copy consumer key to text file (This is used for ClientId later)
     - (Example 3MVG98RqVesxRgQ4xmwdKHqEpPwavMpbMNBmDTS5Lqx...)

 - In `Apps` `Connected Apps` ` Manage Connected Apps`
 - Click Connected app just created (Example CodeAssesment)
   - Click `Edit Policies`
     - Edit OAuth Policies section 
       - Set `Permitted Users` to ` Admin approved users are pre-authorized`

   - Click `Manage Profiles`
     - Add `Hero` and `System Administrator`  (Not sure you need to add System Admins)

 - Copy results from `System.debug(URL.getSalesforceBaseUrl());`
 - to text file (This is the salesforce site)

 - Copy site url from `Digital Experences` `All Sites` (This is the site url)

 - To view results  (Results will only show up once everything else is done)
   - Add tabs for coding assesment and Hero Apex Test Results
   - Add fields to layouts and field level permissions for trainer and System adminstrator


Notes:
 - Some test classes don't run right and don't send every time unknown why

 - Secondary method for installing package on Trial of the Titans

 -  sfdx force:org:list
 -  sfdx force:user:password:generate --targetusername <username>
 -  use the password above to log into the link
 -  https://login.salesforce.com/packaging/installPackage.apexp?p0=04t5e0000003FxU


 - password: nope1902  (Not sure that is needed)
