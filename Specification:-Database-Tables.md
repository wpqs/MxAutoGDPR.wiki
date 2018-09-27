# What is required

Create database tables so your website can implement features to automate its GDPR compliance

# How the requirements can be met

GDPR Compliance is facilitated by designing the database with the following tables:

### Personal Data Schema (PDS) Table
* see [Notes 1,2,3,5](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The PDS table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and records the fields in the database schema which contain personal data.
  * **ID**: primary key (GUID)
  * **Created**: date record was created - records cannot be edited or deleted
  * **CreatorID:** person who created the record - i.e. Data Controller (Foreign key to RPD record)
  * **TableName**: name of the table containing the field (string)
  * **FieldName**: name of the field  (string)
  * **Status:** 0=field or table not implemented, 10=published to production (int in PDF)
  * **UserUpdate:** 0000=user cannot alter, 0001=user can edit, 0010=user can delete record (int in PDF) 
  * **DisplayName**: name of the schema field as described to the user (string)
  * **Description**: description of the schema field (string)
  * **DataType**: reference to data type of the schema field; integer, string, date, etc (Foreign key to DTD record)
  * **DataCategory**: reference to type of personal data; basic, confidential, special, etc (Foreign key to DCD record)
  * **Sources**: possible sources of the data (string, semi-colon delimited)
  * **StorageProtection**: details about encryption, pseudonymisation, security, backups, restore, etc (URL)
  * **StorageArchiving**: details about archiving of the data (URL)
  * **StorageDuration**: how long the information will be stored, frequency of Update/Delete in months (int)
  * **StorageJustification**: justification for Storage Duration (string)
  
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
  * **DisplayName**: name of type as displayed to users (string)
  * **Details**: information about the data type (string)

### Data Category Details (DCD) Table
The DTD table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and contains information about types of personal data; basic, confidential, special, etc
  * **Code**: specific value as used in other tables (int, primary key)
  * **DisplayName**: name of type as displayed to users (string)
  * **Details**: information about the data type including use of encryption, Pseudonymisation, (string)

### Personal Data Flags (PDF) Table
The PDF table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and contains information about integer flags used in fields of other tables 
  * **ID**: primary key (GUID)
  * **TableName**: name of table in which flag is used (string)  
  * **FieldName**: name of field in table using flag (string)
  * **Value**: specific value of flag (int)
  * **Combine**: true=values can be combined, 0000, 0001, 0010, etc, false=only one value (bool) 
  * **Description**: what the specific value means (string)

### Website Terms (WST) Table
The WST table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and provides version control for the website terms and conditions. It also supports different users having different terms and conditions with corresponding to their roles.
  * **Id**: primary key (GUID)
  * **Created**: date T&C created (date)
  * **Title**: Title of terms and conditions - e.g. Terms and Conditions for a Standard User (string)
  * **Description**: purpose and summary of services (long string)
  * **UrdID**: reference to the role associated with these terms and conditions (foreign key to URD table)
  * **Status:** 0=terms not implemented, 10=published to production (int in PDF)
  * **Published**: date T&C published (date)
  * **Updated**: date these T&C were updated - 1/1/1970 if first T&C, or date previous record was updated (date)
  * **Link**: link to HTML containing the terms and conditions (URL)
  * **Hash**: hash value of HTML (int)

For records with matching UrdID values there can only be one record where Published is later than Updated 

### User Terms Acceptance (UTA) Table
* see [Note 9](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The UTA Tables contains records created upon user [registration](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration) and acceptance of Terms and Conditions. One user can grant consent to multiple T&C and one T&C can have multiple user consents, but a user can only have one T&C where Accepted is later than revoked.
 
  * **Id**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **WstID**: reference to terms and conditions (Foreign key to WST)
  * **Accepted**: date accepted by user (date)
  * **Revoked**: date revoked - 1/1/1970 means not revoked, other dates relate to revocation of a previous UTA (date)

### Feature Processing Details (FPD) Table
The FPD Table is managed by the [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) and contains information about features concerned with the processing of personal data.
  * **Id** : primary key (GUID)
  * **Name**: name of the feature (string)
  * **ProcessingBasis**: Legal basis of processing the associated records in the DXP table with foreign keys to this record. (long string)
  * **ProcessingPurpose**: information about the processing performed by the feature. How are associated PDS records processed? Why are they needed? (long string)
  * **ConsentType**: 0=not required, 1=explicit, 2=implied by contract, 3=implied by statute, 4=implied by obligation, 5=implied by use, (int in PDF)
  * **ConsentRefusal**: Implications of refusing to give consent (long string)
  * **ConsentChange**: How the user can change consent, if possible (long string)
  * **Status:** 0=process not implemented, 10=published to production (int in PDF)  
  * **ProcType**: 0001=auto-decision processing, 0010=external transfer (int in PDF)

### External Data Transfer (EDT) Table

  * **Id** : primary key (GUID)
  * **FpdID**: reference to feature processing details (Foreign key to FPD record)
  * **TransferFlag:** xxx0=import, xxx1=export, xx0x=in EU, xx1x=outside EU (int in PDF)  
  * **Name**: Name of party receiving data, if external transfer set (string)
  * **Address**: Address of party receiving data, if external transfer set (string)
  * **CountryCode**: Country code of party receiving data, if external transfer set (string)
  * **Details**: Details including justification and safeguards if export outside EU  (long string)

### Consent X Processing  (CXP) Table 
* see [Note 7, 8](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The CXD Table is managed by [Account Setting](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Account-Settings), though records are created at [User Registration](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration) or when a user's role is changed either by the [User](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Account-Settings) or [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages). A CXP record relates to consent to use all items of personal data required by a particular feature process as defined by a FPD record. A list of personal data items required for the given feaure is obtained from DXP where DXP.FdpID == CXP.FdpID. A list of user roles able to access the given feaure is obtained from RXP where RXP.FdpID == CXP.FdpID. The implications of refusing consent are described in FPD.ConsentRefusal. One user can grant consent to multiple features and one feature can have multiple user consents.

  * **Id** : primary key (GUID)
  * **FpdID**: reference to feature processing details (Foreign key to FPD record)
  * **RpdID**: reference to user who has granted access (Foreign key to RPD record)
  * **ConsentType**: 0=not given, 1=explicit, 2=implied by contract, 3=implied by statute, 4=implied by obligation, 5=implied by use, (int in PDF)
  * **GrantDate**: date consent granted (date)
  * **RevokeDate**: date consent revoked; 1/1/1970 if never revoked, or date consent previously revoked if being regranted (date)

### Role X Processing  (RXP) Table 
* see [Note 5](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

The RPX Table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and builds links between feature processing detail records (FPD) and user role definition records (URD). One process can have multiple roles and one role can have multiple processes.
  * **Id** : primary key (GUID)
  * **FdpID**: reference to feature processing details (Foreign key to FPD record)
  * **UrdID**: reference to role (Foreign key to URD record)
  * **ProcessingFlags**: processing for role 0000=optional, 0001=mandatory (int in PDF)

### Data X Processing  (DXP) Table
* see [Note 5](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)
 
The DXP Table is managed by the [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages) and builds links between feature processing detail (FDP) records and Personal Data Schema (PDS) records (PDS). One process can have multiple data records and one data record can have multiple process records.
  * **Id** : primary key (GUID)
  * **FdpID**: reference to feature processing details (Foreign key to FPD record)  
  * **PdsID**: reference to personal data schema (Foreign key to PDS record)
  * **ProcessingFlags**: 0000=no restrictions, 0001=user may restrict processing (int in PDF)

### Registration Personal Data (RPD) Table 
The RPD table contains the record automatically created when a user [registers](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration) with the website.
  * **ID**: (GUID)
  * **UpdateFlag:** 00000=no update needed, xxxx1=update data retention, xxx1x=accept new T&C, xx1xx=accept PDS change, 
x1xxx=accept FPD or EDT change, 1xxxx=other notification (int in PDF)
  * **NotificationURL:** content of notification to be displayed in Notification Page (URL)
  * **EmailAddress**: user's email address - unique (string)
  * **EmailConfirmed**: 0=not confirmed, 1=confirmed (int in PDF)
  * **Name**: Users first and last names (strings)
  * **UserName**: user's nick-name on the website (string)
  * **ChildFlag**: 1=user < 16 years old, else 0 (int in PDF)
  * **StopComms**: 1=stop sending all communications to user (int in PDF)
  * **RestrictProc**: 1=restricting processing for this user - see note 4 (int in PDF)
  * **LastLogin**: date of the user's last login
  * **LoginCount**: number of logins since last update - see Standard GDPR fields
  * **AccountDeleted**: date the user deleted his/her account - account is active if > 01/01/1970
  * **UrdId**: reference to user's role(s) (foreign key to URD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
 
### General Personal Data (GPD) Tables
* see [Note 5,6](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

GDP tables contain records of personal data created by website processing for a given user that do not need any special measures
  * **ID**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
  * Other fields containing personal data - not special or secure

### Secure Personal Information (SPD) Tables
* see [Note 5,6](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#notes)

SPD tables contain records of personal data created by website processing for a given user that are confidential so need be encrypted, etc
  * **ID**: primary key (GUID)
  * **RpdID**: reference to user (Foreign key to RPD record)
  * **[Standard GDPR Fields](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#standard-gdpr-fields)**: - see below
  * Other fields containing sensitive personal data like credit card details

### Standard GDPR fields 

The following fields need to be included in any table holding personal data. Schema should be designed so that all fields in a table share common attributes like consent type, source. Further the all the fields are created and updated as a entire record. The user can revoke any explicitly given consent, but not other types of consent without selecting  different terms and conditions and thereby changing the associated implied consents.

* **Created**: date the record was created
* **LastUpdate**: date the user last updated or reviewed the record 
* **NextUpdate**: date the user is due to update or review the record
* **Source**: where the data came from, if not the user (string)


# Notes

1. Any PDS record without a corresponding record in the DXP table has no legal basis for processing as there is no link to a FDP record describing the processing.
2. Any PDS records without a corresponding record in the RXP table cannot be accessed as there is no link to a URD record describing the role with the access to the data. PDS data that is only used for internal processing would reference the URD record for the 'system role'.
3. Any PDS records without a corresponding record in the DXP table which references a FPD record with ProcType=0010 cannot be transferred externally.
4. If the user requests restricted processing by setting RestrictProc in his/her Registration Personal Data (RPD) then any records in the DXP table that reference this RPD record and have ProcessingFlags=0001 will have the corresponding feature (FPDId) disabled for this user. This implies that before the execution of a feature a check is made of the user's RPD.RestrictProc so processing only proceeds if all records in the DXP table with FdpID corresponding to the feature have ProcessingFlags=0000. Further, in a production environment, the PdsID corresponding to the personal data schema records have Status=10 as explained in Note 5.
5. The Data Controller is responsible to initiating the addition of fields to the database schema that contain personal data by creating a PDS record and corresponding records in the DXP and RXP tables as well as, if necessary, a FPD record. The Developers are then responsible for implementing these changes, though the Data Controller is responsible for setting PDS.Status=10 upon publishing to production. 
6. A table is defined as either GDP or SPD depending upon the type of personal data it contains. The addition of personal data to a table may require the addition of the Standard GDPR fields defined above if it wasn't previously GDP or SPD.
7. Personal data is initially stored using a certain feature process, so a CXP record is created for the User (CXP.RpdId) and process (CXP.FpdID) with CXP.ConsentType = FPD.ConsentType.  A user who subsequently elects to allow a feature process that shares a collection of personal data publicly (or with some sort of group) would create a further CXP record, so the collection of data is defined by a set of DXP records linking FdpID to PdsID with the roles allowed access defined by a set of RXP records linking FdpID to UrdID.
8. The consent granted and revoked for a particular feature is recorded in a list of CXP records with the same CXP.RpdId and CXP.FpdId such that a new CXP record is created whenever consent is granted. The current CXP record is the one with the most recent grant date which is later than the revoked date. 
9. User acceptance or revocation of particular Terms & Conditions is recorded in a list of UTA records with the same UTA.RpdID such that a new UTA record is created whenever T&C are accepted with UTA.Revoked being either 1/1/1970 or date the previous UTA was revoked. The current UTA record is the one with the most acceptance grant date which is later than the revoked date. 

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Database Tables](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Database-Tables-for-WISA-Core-2.0)



 



