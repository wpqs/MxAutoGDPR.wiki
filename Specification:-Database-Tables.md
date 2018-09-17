# What is required

Create database tables so your website can implement features to automate its GDPR compliance

# How the requirements can be met

GDPR Compliance is facilitated by designing the database with the following tables:

### Personal Data Schema (PDS) Table
* see [Notes 1,2,3](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The PDS table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and records the fields in the database schema which contain personal data.
  * **ID**: primary key (GUID)
  * **Created**: date record was created - records cannot be edited or deleted
  * **CreatorID:** person who created the record - i.e. Data Controller (Foreign key to RPD record)
  * **Table Name**: name of the table containing the field (string)
  * **Field Name**: name of the field  (string)
  * **Status:** 0=field or table not implemented, 10=published to production (int in PDF)
  * **UserUpdate:** 0000=user cannot alter, 0001=user can edit, 0010=user can delete record (int in PDF) 
  * **Display Name**: name of the schema field as described to the user (string)
  * **Data type**: reference to data type of the schema field; integer, string, date, etc (Foreign key to DTD record)
  * **Data category**: reference to type of personal data; basic, confidential, special, etc (Foreign key to DCD record)
  * **Sources**: possible sources of the data (string, semi-colon delimited)
  * **Consent Storage**: 0= consent is optional, 1= consent is needed to store this data (int in PDF)
  * **Consent Refusal**: Implications of refusing to give consent (long string)
  * **Storage Protection**: details about encryption, pseudonymisation, security, backups, restore, etc (URL)
  * **Storage Archiving**: details about archiving of the data (URL)
  
### User Role Definition (URD) Table
* see [Note 2](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The URD Table is managed by the [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) and describes the various roles for users. 
  * **ID**: primary key (GUID)
  * **Name**: name as displayed to user (string)
  * **Code**: users can elect to change roles with the same code (int in PDF)
  * **Status:** 0=role not implemented, 10=published to production (int in PDF)
  * **Purpose**: objective of the role (string)
  * **Description**: capabilities and responsibilities of the role (long string)

### Data Type Details (DTD) Table
The DTD table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and contains information about data types used to store personal data (integers, strings, etc)
  * **Code**: specific value as used in other tables (int, primary key)
  * **Display name**: name of type as displayed to users (string)
  * **Details**: information about the data type (string)

### Data Category Details (DCD) Table
The DTD table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and contains information about types of personal data; basic, confidential, special, etc
  * **Code**: specific value as used in other tables (int, primary key)
  * **Display name**: name of type as displayed to users (string)
  * **Details**: information about the data type including use of encryption, Pseudonymisation, (string)

### Personal Data Flags (PDF) Table
The PDF table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and contains information about integer flags used in fields of other tables 
  * **ID**: primary key (GUID)
  * **Table name**: name of table in which flag is used (string)  
  * **Field name**: name of field in table using flag (string)
  * **Value**: specific value of flag (int)
  * **Combine**: true=values can be combined, 0000, 0001, 0010, etc, false=only one value (bool) 
  * **Description**: what the specific value means (string)

### Website Terms (WST) Table
The WST table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and provides version control for the website terms and conditions. It also supports different users having different terms and conditions with corresponding to their roles.
  * **Id**: primary key (GUID)
  * **Created**: date T&C created (date)
  * **Description**: purpose and summary of services
  * **URDId**: reference to the role associated with these terms and conditions (foreign key to URD table)
  * **Status:** 0=terms not implemented, 10=published to production (int in PDF)
  * **Published**: date T&C published (date)
  * **PreviousId**: Id of previous terms and conditions (GUID, null if no previous)
  * **Link**: link to HTML containing the terms and conditions (URL)
  * **Hash**: hash value of HTML (int)

### User Terms Acceptance (UTA) Table
The UTA Tables contains records created upon user [registration](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration) and acceptance of Terms and Conditions 
  * **Id**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **WebsiteTermsID**: reference to terms and conditions (Foreign key to WST)
  * **Date**: date accepted by user (date)

### Feature Processing Details (FPD) Table
The FPD Table is managed by the [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) and contains information about features concerned with the processing of personal data.
  * **Id** : primary key (GUID)
  * **Name**: name of the feature (string)
  * **Processing Basis**: Legal basis of processing the associated records in the DXP table with foreign keys to this record. (long string)
  * **Processing Purpose**: information about the processing performed by the feature. How are associated PDS records processed? Why are they needed? (long string)
  * **Status:** 0=process not implemented, 10=published to production (int in PDF)  
  * **ProcType**: 0001=auto-decision processing, 0010=external transfer (int in PDF)
  * **Extern Name**: Name of party receiving data, if external transfer set (string)
  * **Extern Address**: Address of party receiving data, if external transfer set (string)
  * **Extern Country Code**: Country code of party receiving data, if external transfer set (string)
  * **Extern Details**: Details about external transfer, if external transfer set. Includes safeguards and justification (long string)
  
### Role X Processing  (RXP) Table (was ADP)
The RPX Table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and builds links between feature processing detail records (FPD) and user role definition records (URD). One process can have multiple roles and one role can have multiple processes.
  * **Id** : primary key (GUID)
  * **UrdID**: reference to role (Foreign key to URD record)
  * **FdpID**: reference to feature processing details (Foreign key to FPD record)
  * **Access Type**: type of access the role defined by UrdID has to the data defined by FdpID and how the user can change this access, if possible (long string)
  * **Consent**: Is explicit user consent for the role to have this access  (boolean)
  * **Consent Refusal**: Implications of refusing to give consent (long string)

### Data X Processing  (DXP) Table 
The DXP Table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and builds links between feature processing detail (FDP) records and Personal Data Schema (PDS) records (PDS). One process can have multiple data records and one data record can have multiple process records.
  * **Id** : primary key (GUID)
  * **PdsID**: reference to personal data schema (Foreign key to PDS record)
  * **FdpID**: reference to feature processing details (Foreign key to FPD record)  
  * **Processing Flags**: 0000=none, 0001=user may restrict processing (int in PDF)
  * **Storage Duration**: how long the information will be stored, frequency of Update/Delete in months (int)
  * **Storage Justification**: justification for Storage Duration (string)
  * **Consent **: Is explicit user consent for this processing  (boolean)
  * **Consent Refusal**: Implications of refusing to give consent (long string)

### Registration Personal Data (RPD) Table 
The RPD table contains the record automatically created when a user [registers](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration) with the website.
  * **ID**: (GUID)
  * **UpdateFlag:** 0000=no update needed, 0001=update data retention, 0010=accept new T&C, 0100=accept PDS change, 1000=other notification (int in PDF)
  * **NotificationURL:** content of notification to be displayed in Notification Page (URL)
  * **Email address**: user's email address - unique (string)
  * **Email confirmed**: 0=not confirmed, 1=confirmed (int in PDF)
  * **Name**: Users first and last names (strings)
  * **User name**: user's nick-name on the website (string)
  * **ChildFlag**: 1=user < 16 years old, else 0 (int in PDF)
  * **StopComms**: 1=stop sending all communications to user (int in PDF)
  * **RestrictProc**: 1=restricting processing for this user - see DXP.Processing Flags (int in PDF)
  * **LastLogin**: date of the user's last login
  * **LoginCount**: number of logins since last update - see Standard GDPR fields
  * **AccountDeleted**: date the user deleted his/her account - account is active if > 01/01/1970
  * **URDId**: reference to user's role(s) (foreign key to URD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
 
### General Personal Data (GPD) Tables
GDP tables contain records of personal data created by website processing for a given user that do not need any special measures
  * **ID**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
  * Other fields containing personal data - not special or secure

### Secure Personal Information (SPD) Tables
SPD tables contain records of personal data created by website processing for a given user that are confidential so need be encrypted, etc
  * **ID**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
  * Other fields containing sensitive personal data like credit card details

### Standard GDPR fields 

The following fields need to be included in any table holding personal data. Schema should be designed so that all fields in a table share common attributes like consent type, source. Further the all the fields are created and updated as a entire record. 

* **ConsentType**: (int in PDF)
  * 0=not given
  * 1=explicit
  * 2=ImpliedByUse
  * 3=impliedByContract
  * 4=impliedByStatute
  * 5=impliedByObligation 
* **PublicFields**: string with names of fields for which the user has granted public access (semicolon delimited)
* **Created**: date the record was created
* **Last Update**: date the user last updated or reviewed the record 
* **Next Update**: date the user is due to update or review the record
* **Source**: where the data came from, if not the user (string)

# Notes

1. Any PDS record without a corresponding record in the DXP table has no legal basis for processing as there is no link to a FDP record describing the processing.
2. Any PDS records without a corresponding record in the RXP table cannot be accessed as there is no link to a URD record describing the role with the access to the data. PDS data that is only used for internal processing would reference the URD record for the 'system role'.
3. Any PDS records without a corresponding record in the DXP table which references a FPD record with ProcType=0010 cannot be transferred externally.  

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Database Tables](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Database-Tables-for-WISA-Core-2.0)



 



