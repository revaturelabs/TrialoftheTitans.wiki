## D3 in Our Project
* Our goal for data visualization in our project was to dynamically render visually appealing graphics in view layer based on record changes in the data model.
* There are several third party javascript libraries for accomplishing this task; however, because there was existing code that implemented D3 js, we decided to see if the library had all the features necessary to support the incoming user stories in our developer backlog.
* Moving on, here’s how we implemented D3 charts into our Lightning Web Components.

## Security
* Salesforce implements various security measures to help protect its users from external attacks when accessing the platform. This was a challenge for us as developers, as our implementation needed to comply with these security policies.
* There were several proverbial hoops to jump through to use D3 in our business.
* The first was uploading the D3 library as a static resource in our organization, and using the Platform Resource Loader module of the Lightning Framework to meet Salesforce’s Content Security Policy.
* And secondly, we used the LWC DOM equals manual directive to allow the D3 javascript code to directly manipulate HTML elements within individual components and conform to DOM Access Containment restrictions.
* By researching extensively through Salesforce documentation, we were able to successfully integrate D3 with Salesforce metadata in order to meet our business requirements.

Sources:
https://developer.salesforce.com/docs/component-library/documentation/en/lwc/lwc.js_third_party_library
