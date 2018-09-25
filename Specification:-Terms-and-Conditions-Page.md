# What is required

### Display Terms and Conditions
The content of the website's terms and conditions page depends upon the selected role. If the user isn't logged-in then the terms and conditions for the [guest role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages#creating-predefined-roles) are displayed.
  
- Specific section in Terms and Conditions for GDPR containing:
  - text: Rights of the Data Subject and how they are upheld by the website
  - text: How make a complaint to Data Controller or Supervisory Authority
  - list: categories of personal data held by website together with description about the way they are handled (encryption, etc)
  - list: user role, capabilities and responsibilities
  - list: features for terms and conditions 
     - processing details: legal basis, purpose, consent type
     - processing type and details of any transfer to external party
     - list of roles with access to the feature and the user's data
     - list personal data needed for the process including
        - display name, data type, data category, storage duration
  - text: updating personal data 
    - explain the need to update - e.g. use period expired, change in PDS, etc
    - explain the mechanisms to prompt for update - e.g. email, next login
    - explain how to update at other times with appropriate link to website
  - text: provide appropriate links to the website and explain how to:
    - obtain, change or delete personal data
    - change inaccurate personal data or delete it
    - change who has access to your personal data
    - generate a data subject request 
    - request a review of automated decision  
    - request stop of communications
    - request restriction of processing
    - revoke consent  
    - delete your account and information about what is not deleted
  - text: General details about handling security for the categories of personal data listed
    - text: mechanisms implemented to ensure personal data kept confidential
    - text: mechanisms to ensure the availability of the website, restore data, etc
  - text: Contact details for the Data Controller
  - text: Information about where processing is done
- Notification of new or changes in T&C
### Other Actions
- Accept Terms and Conditions
- Create a collection of terms and conditions
- Notification of change to terms and conditions
- Publish terms and conditions

# How the requirements can be met
 
### Display Terms and Conditions
Terms and Conditions are displayed for informational purposes and also as part of allowing the user to select another role that has more acceptable terms and conditions. The [WST Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#website-terms-wst-table) defines the collection of terms & conditions for the website.   

```
- Find roles for user to select where  URD.Code == RPD.UrdID.Code
  - List WST records for these roles WST.UrdID == list.UrdID
- Populate dropdown with above list of WST records
- Set Selected WST as the dropdown item where WST.UrdID == RPD.UrdID

``` 
Terms and Conditions are presented as a document template with ection headed **General Data Protection Regulations (GDPR)** as well as subsections that can be dynamically inserted as part of its rendering in a HTML page. The document template is stored in a BLOB referenced by WST.Link. The following subsections are dynamically inserted:

- display a dynamically created list of categories of personal data from [DCD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables)
- display a dynamically created list of user roles relevant to the user's selected role [URD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables)
- display a dynamically created list of feature processing details associated with the user's selected role [FPD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table) and for each feature
  - display a dynamically created list of personal data items [PDS Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables) with fields; _display name, data type, data category, consent store, consent display, storage duration, access roles, access external_ 

### Accept Terms and Conditions

A user must accept the terms and conditions that apply to their role, or select a different role, or logoff
```
- find user's RPD record
- set user's RPD.UrdId = new role
- set user's RPD.UpdateFlag = 0010
- force user to logoff so prompted to accept T&C for role at next login


- if user's RPD.UpdateFlag=xx1x display checkbox to confirm acceptance of new or changed terms and conditions
  - upon acceptance create new UTA record and clear RPD.UpdateFlag=xx1x   

- find user's RPD record
- search WST table for records with WST.UrdID matching RPD.UrdID
  - where WST.Published is later than WST.Updated
- create dropdown list with latest T&C from the WST table with matching WST.UrdId.Codes
  - display content defined by selected WST record's WST.Link
- if accepted 
  - create UTA record where UTA.RpdID = user's RPD and UTA.WstID = WST displayed.
  - set user's RPD.UpdateFlag = 0000
else
  - logoff (user has to accept T&C defined by the WST record referenced in dropdown)

  - Create a record for the UTA table 
    - Date - current date
    - RpdID - user's RPD ID
    - WstId - latest record in Website Terms table
``` 
### Create a collection of terms and conditions

- Implemented in [Data Controller Pages](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages#menu-action-create-a-collection-of-terms-and-conditions)

### Change to terms and conditions

- Implement change in [Data Controller Pages](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages#menu-action-create-a-collection-of-terms-and-conditions)
- Implement notification in [Notification Page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Notifications-Page)
- Ask users to accept change at next login or [force logoff](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions#forcelogoff)

```
- create a list of users impacted by the change (RPD.UrdID == URD.Id)
- for each user in list
  - find user's RPD record
  - set user's RPD.UrdId = new role
  - set user's RPD.UpdateFlag = 0010
  - [optional] force user to logoff so prompted to accept T&C for role at next login
```


### Publish terms and conditions

- Implemented in [Data Controller Pages](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages#menu-action-go-live-processing)

# Reference Implementations

- Template Terms and Conditions
- WISA Core 2.0 MVC
  - [Integration of Categories of Personal Data - DCD](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Categories-of-Personal-Data-for-WISA-Core-2.0)
  - [Integration of List of User Roles - URD](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-List-of-User-Roles-for-WISA-Core-2.0)
  - [Integration of List of Personal Data Items - PDS](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-List-of-Personal-Data-Item-for-WISA-Core-2.0)

