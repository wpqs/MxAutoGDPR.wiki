# What is required


# How the requirements can be met

GDPR Compliance is facilitated by designing the database with the following tables:

### Personal Data Schema (PDS) Table

The PDS table records the fields in the database schema which contain personal data. It contains:
  * **Created**: date record was created (records cannot be edited or deleted)
  * **CreatorID:** Foreign key to RPD record of person who created the record (Data Controller) 
  * **Field Name**: name of the field in the schema (string)
  * **Table Name**: name of the table containing the schema field (string)
  * **Display Name**: name of the schema field as described to the user (string)
  * **Data type**: Foreign key to DTD record - data type of the schema field; integer, string, date, etc
  * **Data category**: Foreign key to DCD record - type of personal data; basic, confidential, special, etc
  * **Sources**: possible sources of the data (string, semi-colon delimited)
  * **Consent Storage**: 0= consent is optional, 1= consent is needed to store this data (int in PDF)
  * **Consent Public**: 0= consent is optional, 1= consent is needed to publicly display this data (int in PDF)
  * **Consent Refusal**: Implications of refusing to give consent (long string)
  * **Processing Basis**: Legal basis of processing this information (long string)
  * **Processing Purpose**: What is the field used for, why does the website need it, how will it be processed, etc (long string)
  * **Processing Flags**: 0000=none, 0001=user may restrict processing (int in PDF)
  * **Processing Automated**: Foreign Key to AutoDecisionProc table - see below
  * **Storage Protection**: link to HTML with details about encryption, pseudonymisation, security, backups, restore, etc
  * **Storage Duration**: how long the information will be stored, frequency of Update/Delete in months (int)
  * **Storage Justification**: justification for Storage Duration (string)
  * **Storage Archiving**: link to HTML with details about archiving of the data
  * **Access Roles**: details of the system roles and the type of access they have to the information (long string)
  * **Access Setting**: default type of access (private, public) and how the user can change access to the data
  * **Access External**: 0=no external access permitted, 1=access permitted to external systems (int in PDF)
  * **Transfer Recipients**: array of information about people or organisations that might receive the data (json)
    * Name, Address, Country code, Safeguard (link to HTML), class | individual
  
### Registration Personal Data (RPD) Table 
The RPD table contains the record created when a user registers with the website.
  * **Email address**
  * **Name** (First, Last)
  * **User name**
  * **ChildFlag**: 1=user < 16 years old, else 0
  * **StopComms**: 1=stop sending all communications to user (int in PDF)
  * **RestrictProc**: 1=restricting processing for this user (int in PDF)
  * **LastLogin**: date of the user's last login
  * **LoginCount**: number of logins since last update - see Standard GDPR fields
  * **AccountDeleted**: date the user deleted his/her account (account is active if > 01/01/1970)
  * **URDId**: Foreign key to URD record
  * **Standard GDPR fields** - see below

### User Role Definition (URD) Table


### General Personal Data (GPD) Tables
GDP tables contain records of personal data for a given user that do not need any special measures
  * **RpdID**: Foreign key to RPD record
  * **Standard GDPR fields** - see below
  * Other fields containing personal data - not special or secure

### Secure Personal Information (SPD) Tables
SPD tables contain records of personal data for a given user that are confidential so need be encrypted, etc
  * **RpdID**: Foreign key to RPD record
  * **Standard GDPR fields** - see below
  * Other fields containing sensitive personal data like credit card details

### Data Type Details (DTD) Table
DTD tables contain information about data types used to store personal data (integers, strings, etc)
  * **Code** - specific value as used in other tables (int, primary key)
  * **Display name** - name of type as displayed to users (string)
  * **Details** - information about the data type (string)

### Data Category Details (DCD) Table
DTD tables contain information about types of personal data; basic, confidential, special, etc
  * **Code** - specific value as used in other tables (int, primary key)
  * **Display name** - name of type as displayed to users (string)
  * **Details** - information about the data type (string)

Personal Data Flags (PDF) Table
PDF tables contain information about integer flags used in fields of other tables 
  * **ID** (GUID)
  * **Table name** - name of table in which flag is used (string)  
  * **Field name** - name of field in table using flag (string)
  * **Value** - specific value of flag (int)
  * **Combine** - bool (true=values can be combined, 0000, 0001, 0010, etc) 
  * **Description** - what the specific value means (string)

### Website Terms (WST) Table
WST tables define versions of the website terms and conditions
  * **Id** (GUID)
  * **Created** (Date)
  * **Published** (Date) - date T&C published
  * **Link** link to HTML containing the terms and conditions
  * **Hash** hash value of HTML

### User Terms Acceptance (UTA) Table
UTA Tables record user acceptance of Terms and Conditions 
  * **Id** (GUID)
  * **RpdID**: Foreign key to RPD record
  * **WebsiteTermsID**: Foreign key to Website Terms record
  * **Date**: date accepted by user (Date)

### AutoDecisionProc (ADP) Table
ADP Tables contain details about automatic decision processes that apply to particular types of user (Role).
  * **Id** (GUID) 
  * **RpdID**: Foreign key to RPD record
  * [not yet defined]
Note: e used by multiple processes and one process can use multiple PDS fields)

### Standard GDPR fields 

The following fields need to be included in any table holding personal data. Schema should be designed so that all fields in a table share common attributes like consent type, source. Further the all the fields are created and updated as a entire record. 

* **ConsentType**: int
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

# Reference Implementations

* Creation of SQL Tables for WISA20



 



