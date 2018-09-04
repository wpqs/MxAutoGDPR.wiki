# Introduction

GDPR Compliance is facilitated by adding the following database tables

* Registration Personal Data (RPD) Table (needed for authentication, login, etc containing)
  * Email address
  * Name (First, Last)
  * User name
  * Standard GDPR fields - see below

* Basic Personal Data (BPD) Table
  * Foreign key to Standard Personal Information Table
  * Standard GDPR fields - see below
  * Other fields containing personal data

* Secure Personal Information (SPD) Table
  * Foreign key to Standard Personal Information Table
  * Standard GDPR fields - see below
  * Other fields containing sensitive personal data like credit card details

* Personal Data Registry (PDR) Table



### Standard GDPR fields - fields to be included in any table holding personal data

* ConsentType: int
  * 0=not given
  * 1=explicit
  * 2=ImpliedByUse
  * 3=impliedByContract
  * 4=impliedByStatute
  * 5=impliedByObligation 
* PublicFields: semicolon delimited string with names of fields for which the user has granted public access)
* CreateDate: date the record was created
* LastUpdate: date the user last updated or reviewed the record 
* NextUpdate: date the user is due to update or review the record




 



