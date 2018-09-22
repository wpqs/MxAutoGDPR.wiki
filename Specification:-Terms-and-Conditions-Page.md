# What is required

- Specific section for GDPR containing:
  - text: Rights of the Data Subject and how they are upheld by the website
  - text: How make a complaint to Data Controller or Supervisory Authority
  - list: categories of personal data held by website together with description about the way they are handled (encryption, etc)
  - list: user role, capabilities and responsibilities
  - list: features for terms and conditions 
     - processing details: legal basis, purpose, consent type
     - processing type and details of any transfer to external party
     - list of roles with access to the feature and the user's data
     - list personal data needed for the process including
        - display name, data type, data category, storage duration, 
  - text: explain how to:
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
  
# How the requirements can be met

### Create a collection of terms and conditions

```
- for each role in URD
  - create a WST record
    - set WST.created as current date
    - set WST.description as purpose and summary of feature collection
    - set WST.UrdID= role.ID
    - set WST.Status = 0 (not published)
    - if WST record with same UrdID not found
      - set WST.Updated as 1/1/1970
    - else for latest WST.Updated
      - for both new and existing WST set WST.Updated as current date
   - create a T&C document with section placeholders and store in a blob
   - set WST.Link as reference for blob used to store T&C document
   - set WST.Hash as hash for T&C document  
``` 

### Publish terms and conditions

Create a T&C section headed **General Data Protection Regulations (GDPR)**:
  - selection of T&C displays content in page as defined by [WST](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#website-terms-wst-table)
- copy sections from the template (below) and insert details specific to your website
- add links to the pages on your website responsible for
  - implementing the 'how to' items
  - asking users to check and update their personal data when its use period has expired
- display a dynamically created list of categories of personal data from [DCD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables)
- display a dynamically created list of user roles [URD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables)
- display a dynamically created list of personal data items [PDS Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables) with fields; _display name, data type, data category, consent store, consent display, storage duration, access roles, access external_ 
- if user's RPD.UpdateFlag=xx1x display checkbox to confirm acceptance of new or changed terms and conditions
  - upon acceptance create new UTA record and clear RPD.UpdateFlag=xx1x
   
A user is only properly assigned to a role after he/she has accepts the terms and conditions that apply to the role
```
- find user's RPD record
- set user's RPD.UrdId = new role
- set user's RPD.UpdateFlag = 0010
- force user to logoff so prompted to accept T&C for role at next login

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
# Reference Implementations

- Template Terms and Conditions
- WISA Core 2.0 MVC
  - [Integration of Categories of Personal Data - DCD](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Categories-of-Personal-Data-for-WISA-Core-2.0)
  - [Integration of List of User Roles - URD](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-List-of-User-Roles-for-WISA-Core-2.0)
  - [Integration of List of Personal Data Items - PDS](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-List-of-Personal-Data-Item-for-WISA-Core-2.0)

