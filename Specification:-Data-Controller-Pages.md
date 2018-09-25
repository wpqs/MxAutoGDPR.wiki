# What is required

To implement GDPR in respect of the duties of a Data Controller a user with the [Controller role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) needs to:
- Control of the website 
  - complete shutdown
  - removal of services
- Notify users about
  - a data breach
  - changes in the purposes for which the personal data was collected or way it is processed
  - changes in the GDPR section of the website's terms and conditions
  - events related to their personal data (transfer, expiry of storage duration, etc)
  - other events related to GDPR
- Control of website design and operation in respect to the collecting and processing personal data  

# How the requirements can be met

When a user registers with the [Controller role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) logs-in the following features are provided by menus and pages that are only accessing to users with such a role.

### Control of the website 

In event of a data breach or other serious event
  - [Website Control Page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Website-Control-Page) - shutting down the website or restricting services

### Notify users

  - [Notifications Page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Notifications-Page)  
    - Notification of a Data Breach
    - Notification to Data Subjects (individual, categories or all) about changes terms and conditions, etc
    - General Notifications to Data Subjects

### Control of website design and operation

  - Creating, Viewing, Editing and Deleting records in various GDPR Tables
    - [DTD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#data-type-details-dtd-table) - Data Type Details table gives a user understandable description for the fundamental types of personal data in terms of being integers, strings, etc
    - [DCD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#data-category-details-dcd-table) - Data Category Details table gives a user understandable description for the categories of personal data in terms of being confidential, special, basic, etc
    - [PDF](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-flags-pdf-table) - Personal Data Flags table contains information about the meaning of integer flags used in the database tables.
  - Menu Actions 
    -  Create a collection of terms and conditions
    -  Create a collection of Feature Processing Detail records
    -  Create a collection of Personal Data Schema records
    -  Assign a collection of Personal Data Schema records to a Feature Processing Details record
    -  Assign a collection of Feature Processing Details to a role
    -  Go Live Processing

### Menu Action: Create a collection of terms and conditions

- [WST](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#website-terms-wst-table); Web Site Terms Table contains references to all versions of the website terms and conditions. Users are notified by email about any change in Terms & Conditions and at next [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login).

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

Terms and Conditions are presented as a document template with a section headed **General Data Protection Regulations (GDPR)** as described in [Website Terms and Conditions](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page#what-is-required). The document template is created using some sort of HTML editor and stored in a BLOB referenced by WST.Link. 

### Menu Action: Create a collection of Feature Processing Detail records

- [FPD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table); Feature Processing table contains information about the various processes implemented by the website that operate on personal data including the legal basis of the processing, what the process does, how it is performed, and why personal data is needed. 


### Menu Action: Create a collection of Personal Data Schema records

- [PDS](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-schema-pds-table); Personal Data Schema table acts as a registry of the tables and fields in the database that hold personal data as well as defining their type, use, how consent is managed, storage duration, access and transfer. Users are notified by email about any changes to the PDS that might impact them and at next [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login).

### Menu Action: Assign a collection of Personal Data Schema records to a Feature Processing Details record

- [DXP](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#data-x-processing--dxp-table); Data X Processing table builds links between feature processing ([FPD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table)) records and personal data schema ([PDS](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-schema-pds-table)) records so allowing associations between the data and its processing mechanisms.

### Menu Actions: Assign a collection of Feature Processing Details to a role

- [RXP](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#role-x-processing--rxp-table); Role X Processing table builds links between feature processing ([FPD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table)) records and  user role definition ([UDR](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#user-role-definition-urd-table)) records so allowing associations between the way personal data is processed and the people allowed to access such processes. For example a Standard user role might be limited to viewing his/her own personal data whereas an Admin user role might be able to view certain items of any user's personal data. 

### Menu Action: Go Live Processing

The Data Controller creates new PDS, WST, FPD records to initiate the development work needed to support them. Therefore records for items that have not yet been implemented in production have their status field set accordingly (typically 0) so website production code will ignore them. Admin is responsible for creating any new URD records required to support such changes.

The Data Controller may or may not [notify](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Notifications-Page) users of the impending change, but must notify them about changes that impact the way their personal data is processed at Go Live. Therefore it is envisioned that part of the Go Live process will logoff all users and cause automatic notifications to be sent so users can accept modified terms and conditions at next login. 

# Reference Implementations

- WISA Core 2.0 MVC
  - [Integration of Data Controller Website Control Page](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-Website-Control-Page-for-WISA-Core-2.0)
  - [Integration of Data Controller Email Notification Page](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-Email-Notification-Page-for-WISA-Core-2.0)
  - [Integration of Data Controller PDS Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-PDS-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller DTD Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-DTD-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller DCD Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-DCD-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller PDF Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-PDF-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller WST Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-WST-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller RXP Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-RXP-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller DXP Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-DXP-Pages-for-WISA-Core-2.0)
