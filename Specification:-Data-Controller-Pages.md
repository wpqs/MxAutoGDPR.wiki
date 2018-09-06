# What is required

Menus and pages accessible to a user with the [Controller role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) are needed to implement GDPR in respect of the duties of a Data Controller:

- Notification of users about
  - a data breach
  - changes in the purposes for which the personal data was collected or way it is processed
  - changes in the GDPR section of the website's terms and conditions
  - events related to their personal data (transfer, expiry of storage duration, etc)
  - other events related to GDPR

- Control of the website in event of a data breach or other serious event
  - complete shutdown
  - removal of services

- Control of website design and operation in respect to the collecting and processing personal data  

# How the requirements can be met

When a user registers with the [Controller role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) logs-in the following features are provided:
- **Menus and Pages only accessible to users with Data Controller role**
  - Website control page - shutting down the website or restricting services
  - Email notifications page  
    - Notification of a Data Breach
    - General notification to Data Subjects (individual, categories or all)
  - Creating, Viewing, Editing and Deleting records in the GDPR Tables
    - PDS - including notification about change in
      - purposes for which the personal data was collected or way it is processed
      - Change in details about their personal data (time before expiry, transfers, etc)
    - DTD
    - DCD
    - PDF
    - WST - including notification about change in
      - Terms & Conditions
    - ADP 

# Reference Implementations

- WISA Core 2.0 MVC
  - [Integration of Data Controller Website Control Page](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-Website-Control-Page-for-WISA-Core-2.0)
  - [Integration of Data Controller Email Notification Page](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-Email-Notification-Page-for-WISA-Core-2.0)
  - [Integration of Data Controller PDS Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-PDS-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller DTD Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-DTD-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller DCD Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-DCD-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller PDF Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-PDF-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller WST Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-WST-Pages-for-WISA-Core-2.0)
  - [Integration of Data Controller ADP Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Data-Controller-ADP-Pages-for-WISA-Core-2.0)
