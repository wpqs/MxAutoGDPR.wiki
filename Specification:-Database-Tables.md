# Introduction

GDPR Compliance is facilitated by designing the database with the following tables:

### Personal Data Registry (PDR) Table

### Registration Personal Data (RPD) Table 
This table contains the record created when a user registers with the website.
  * Email address
  * Name (First, Last)
  * User name
  * Standard GDPR fields - see below

### Basic Personal Data (BPD) Table
This table contains records of personal data for a given user that do not need any special measures
  * Foreign key to Standard Personal Information Table
  * Standard GDPR fields - see below
  * Other fields containing personal data - not special or secure

### Secure Personal Information (SPD) Table
This table contains records of personal data for a given user that need to be encrypted, etc
  * Foreign key to Standard Personal Information Table
  * Standard GDPR fields - see below
  * Other fields containing sensitive personal data like credit card details

### Standard GDPR fields 

The following fields need to be included in any table holding personal data

* ConsentType: int
  * 0=not given
  * 1=explicit
  * 2=ImpliedByUse
  * 3=impliedByContract
  * 4=impliedByStatute
  * 5=impliedByObligation 
* PublicFields: string with names of fields for which the user has granted public access (semicolon delimited)
* Created: date the record was created
* LastUpdate: date the user last updated or reviewed the record 
* NextUpdate: date the user is due to update or review the record




 



