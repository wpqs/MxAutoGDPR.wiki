# What is required

- Validation of user against supplied credentials (password, or external auth) - needed to confirm identity of user
- Ask user to accept any changes to [terms and conditions](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page) or new terms and conditions resulting from a change to their role - needed to update legal contract
- Ask user to accept any changes to [PDS table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-schema-pds-table) - needed to perform lawful processing
- Ask user to accept any changes to [FPD table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table) or associated [EDT table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#external-data-transfer-edt-table) - needed to perform lawful processing
- Ask user to check and confirm need for retention of their personal data [(account settings - update)](https://github.com/wpqs/GDPR-Samples/wiki/Specification%3A-Account-Settings) - needed to implement requirement for deleting data after it is no longer required
- Notification of some issue - needed to advise about possible data breaches, etc 
- Access to website pages containing personal data is restricted to the owner of the data and other roles with access rights as detailed in the Terms and Conditions - needed to secure user data.

# How the requirements can be met

- Login page with processing to
  - validate the user against supplied credentials
  - update users RPD record with date of last login, increment login count
  - if periodic updating is needed then redirect user to the [account settings page](https://github.com/wpqs/GDPR-Samples/wiki/Specification%3A-Account-Settings). 
    - RPD.UpdateFlag is set if RPD.NextUpdate < RPD.LastLogin. RPD.NextUpdate is set by last update processing.
  - if acceptance of new terms and conditions is needed then redirect user to the [T&C page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page). 
    - RPD.UpdateFlag is set for effected users when [Data Controller adds new record to WST table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) or when user elects to change role. 
  - if acceptance of changes in PDS is needed then redirect user to the [account settings page](https://github.com/wpqs/GDPR-Samples/wiki/Specification%3A-Account-Settings). 
    - RPD.UpdateFlag is set for all users when [Data Controller changes PDS table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) or when user elects in [account settings page](https://github.com/wpqs/GDPR-Samples/wiki/Specification%3A-Account-Settings)  
  - if user notification of some issue is need then redirect user to the [notifications page](https://github.com/wpqs/GDPR-Samples/wiki/Specification%3A-Notifications-Page). 
    - RPD.UpdateFlag is set for all users when [Data Controller sets a notification](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages)   
- Menus and page access restricted by login user's role 
- page content restricted by RPD record so only user's data is displayed or allowed to be changed (unless user role permitted as described in terms and conditions.

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Login](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Login-for-WISA-Core-2.0)