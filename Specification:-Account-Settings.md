# What is required

- Allow the user to 'delete' their account - needed to implement right to erasure [art 17](https://gdpr-info.eu/art-17-gdpr/). 
- Periodic Update - needed so only required data is retained.
- Acceptance of changes:
  - Accept changes to way personal data is processed - needed for legal processing
  - Accept changes to terms and conditions - needed for legal processing
- Settings to control storage and processing of personal data 
- Control of Personal Data
  - Deleting or updating personal data - needed to ensure personal data is correct
  - Revoking consents - needed to comply with article xxx
  - Settings to control visibility of personal data to others (default private)
  - Importing and exporting your personal data
- Requests to Data Controller
  - Reporting defects
  - Asking for human review of an automated decision
  - Making a complaint
  - Restricting the processing of personal data - needed for processing complaints
  - Restricting communications from the website - needed to comply with article xxx
  - (anything else)
- Report Generation
  - Acceptance of Terms and Conditions
  - Data Subject Report
  - Automated Decision Making Report
  - Account deletion 
 
# How the requirements can be met

### Deleting account

- RPD record (and other associated record) does not need to be deleted. It is enough to remove or randomise any data that might uniquely identify the user - i.e. full name, email address, nick-name. Special consideration needs to be given to any postings by the user that contain similar identifying information. Account deletion need to remove login rights (i.e. change role associated with the record to 'ghost')

- **Note 1:** An Account Deletion report is produced as part of the Account Deletion process. This report would not usually be regenerated so the user should be prompted to make a copy. The Deletion Report allows the user to confirm that their RPD record is now anonymized so cannot be recovered.
- **Note 2:** The user's RPD.Id must not be disclosed during the production of any reports or otherwise displayed as this might allow identification after deletion.

### Periodic Data Update Processing

This processing is invoked automatically at [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login) when the RDP.NextUpdate < RDP.LastLogin (current date) or when RDP.UpdateFlag is set.

- Prepare an update list
```
- Get a list of GDP or SPD tables from PDS table
  - foreach table in the list
    - Get a list of records in the table that reference the user's RDPId
      - foreach record in the list
        - if NextUpdate < RDP:LastLogin
          - add item to update list
            - add details from PDS about the record
            - add data from the record
 ```
- Display the update list to the user and allow selection of action; retain, edit or delete
- Process the actions
```
  - edit
    - update the record
   - delete
     - Delete the record (or set RDPId reference to a ghost user)
  - retain, edit, or delete
      - LastUpdate = RDP:LastLogin
      - NextUpdate = RDP:LastLogin + item:PDS:Storage Duration
      - Reset UpdateFlag = xxx1

```
- Set RDP:NextUpdate
```
- Get a list of GDP or SPD tables from PDS table
  - foreach table in the list
    - Get a list of records in the table that reference the user's RDPId
      - foreach record in the list
        - update RDP:NextUpdate so it is the earliest of all records in the list
```

### Acceptance of changes in type of personal data or its processing

This processing is invoked automatically at [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login) when  RDP.UpdateFlag is set as a consequence of the Data Controller changing [PDS](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-schema-pds-table), [FPD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#feature-processing-details-fpd-table) or [EDT](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#external-data-transfer-edt-table) records. The user will also receive [Notification](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Notifications-Page) about the change which will contain details of specific changes to these records, justification for the changes and implications for the user.

```
- prompt user to review the change notification 
- prompt user to create a Data Subject Report 
- display updated Terms & Conditions (with options to select alternatives)
- display checkbox for acceptance
    - if change NOT accepted
      -  logoff user
    - else
      - Set the user's UTA.RevokedDate as current date (revokes UTA) 
      - Set the user's RPD.UrdId record to the selected role's URD.Id
      - Set the user's RPD.UpdateFlag  0010=accept new T&C.
      - Force the user to Login again
```

**Note:** Users who do not accept the new terms and conditions reflecting the change, or who do not select a different role (with different terms and conditions) cannot login
 
### Settings to control storage and processing of personal data  

The storage and processing personal data is primarily determined by user role as selected by the user at acceptance of  [Terms and Conditions](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page#display-terms-and-conditions-1) or as set by [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages). Therefore by changing role a user can alter the amount of personal data stored and the way it is processed. A User Role Definition (URD) record contains the Code field. User can elect to change roles so long as the code remains the same. For example, there might be role named 'standard user' with code 5 and another role named 'limited user' with the same code 5. In such an instance a user might elect to switch between these two roles, though they would also need to accept different Website terms by creating a new record in the UTA table. Website terms (WST) apply to one or more roles and specify the features available to the role(s). 

```
- Get a list of URD records with URD.Code that match the user's current URD.Code
- Allow the user to select a different role from this list - URD.Id
- Find the WST record for the selected role and display WST.Link so the user can view T&C
- Upon acceptance of these T&C
    - Set the user's UTA.RevokedDate as current date (revokes UTA) 
    - Set the user's RPD.UrdId record to the selected role's URD.Id
    - Set the user's RPD.UpdateFlag  0010=accept new T&C.
    - Force the user to Login again
```

**Note 1**: The website [Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) can change a user's role without the restriction of the URD.Code being the same. A website might also implement other mechanisms that allow users to change roles with different URD.Codes, like upgrading their account for a fee. Users may only have one role, though certain roles might be a combination of other roles. 

**Note 2**: Changing roles involves a user accepting different terms and conditions as defined by the WST.UrdID. Typically this means accepting a different set of Features as defined by the collection of records in the RXP table sharing the same RXP.UrdID. Therefore a user might change roles to avoid the processing of certain personal data as defined by the collection of records with the same DXP.FdpID value, but different DXP.PdsID values.This supports GDPR suggestion that website should not adopt an all or nothing approach to accepting terms and conditions.

**Note 3**: GDPR-Samples does not currently support the requirement to allow users having the same role to form groups so that certain personal data can be accessed by users in the same group, but not by users who are not members of the group. However, it is envisaged that such a requirement could be addressed by implementing a table like [RXP](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#role-x-processing--rxp-table), but cross-linking Group.ID to FDP.ID - see [Admin Notes](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages#notes) for further details.

### Deleting or updating personal data

The Personal Data Schema (PDS) table holds a record for each field in the database schema that holds personal data. Each such field is held in a RDP, GPD or SPD table and referenced by its table name and field name. This information is used to create a Data Subject Report. The user can delete or update their personal data by generating a Data Subject Report and then selecting the data items they want to change as referenced by their PDS.DisplayName.

``` 
- prompt user to generate a Data Subject Report
- prompt user to enter the PDS.DisplayName
- find PDS record for display name 
- find corresponding record from RDP, GPD or SPD table (PDS.TableName, PDS.FieldName)
- prompt user to perform actions according to PDS.UserUpdate value (delete, edit)
- update the record from RDP, GPD or SPD table 
``` 

### Restricting the processing of personal data

The user's Registration Personal Data record has the field RPD.RestrictProc which can be set to restrict processing of the user's personal data as identified by PDS records and held in RDP, GDP and SDP tables. The [Help Function](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions) **IsProcAllowed()** is passed the RPD.RestrictProc as well as the appropriate Feature Processing Details (FPD) record so it can return true or false depending on the ProcessingFlags values found in matching DXP records. 

``` 
- Call IsProcAllowed() at the start of any feature processing code
- Continue if true, else display error 
``` 
  
### Restricting communications from the website

The user's Registration Personal Data record has the field RPD.StopComms which can be set to stop the user being sent  all but essential  communication like notification of a data breach.  The [Help Function](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions) **IsStopComms()** is passed the RPD.StopComms flag and returns false is communications are permitted

``` 
- Call IsStopComms() at the start of any communication sending code
- Continue if false, else display error 
 
``` 
### Granting and Revoking consents

The Feature Processing Details (FPD) table describes all processing of personal data performed by the website including the process of storing the data in the first instance. The DXP table cross-references particular processing as defined by a FPD record with collection of the Personal Data Schema (PDS) items needed for such processing. In addition the CXP table cross-references particular processing with the user's RPD record. Therefore creating a CXP record is how a user grants explicit consent for specific feature processing of a collection of PDS records and deleting such a CXP record is how consent is revoked. In addition CXP records are created automatically by the website in cases where consent is implied in some way as defined by the FPD.ConsentType field. 

The revoking of consents is implemented as follows:
``` 
- list CXP record SORT by CXP.GrantDate
    - where CXP.RpdID == RPD.Id AND CXP.FpdID == FPD.Id
    - where CXP.ConsentType == explicit
    - where CXP.GrantDate later than CXP.RevokeDate
- if CXP record found 
    - if prompt: revoke consent
    -   delete CXP record
``` 

The granting of consents is implemented as follows:
``` 
- list RXP records
   - where RXP.UrdID == RPD.UrdId AND RXP.FdpID not found in CXP
      - where CXP.FdpID == RXP.FdpID AND CXP.RpdID == RPD.Id
- for each RXP record
   - find FDP record where RXP.FdpID == FDP.Id AND FDP.ConsentType == Explicit
   - display FDP.Name, FDP.ProcessingPurpose, FDP.ConsentRefusal, FDP.ProcType
   - list EDT records where EDT.FpdID == FDP.Id
   - for each EDT record
     - display EDT.Name, EDT.Address, EDT.CountryCode, EDT.Details, EDT.TransferFlag
   - list DXP records where DXP.FpdID == FDP.Id
   - for each DXP record
     - find PDS record where PDS.Id == DXP.PdsId
     - display PDS.DisplayName, PDS.Description, PDS.DataCategory, Link to PDS full details
   - prompt: grant consent for FPD
   - if consent granted
     - create CXP record
       - CXP.FpdID = FDP.Id
       - CXP.RpdID = RPD.Id
       - CXP.ConsentType = explicit
       - CXP.GrantDate = current date
       - CXP.RevokeDate = 1/1/1970 or last CXP.RevokeDate for previous CXP
``` 
**Note 1:** The same PDS record may be used by many processes so may have multiple CXP records; one consent for each FPD record. 

**Note 2:** The [Help Function](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions) **IsConsentGiven()** is passed the Feature Processing Details (FPD) record and User's RPD.Id so it can return true or false depending on the Consent values found in matching CXP records. 

### Importing and exporting your personal data

Personal data used by the website is defined by the [PDS](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-schema-pds-table) records. These records are used to create JSON data structures which allow a user to import or export their personal data. These JSON data structures can be downloaded as files from the Account Settings page. 

- JSON export file allows transfer of personal data to another website. It contains a collection of fields corresponding to PDS records. They are named according to the PDS.DisplayName, have their data type defined by PDS.DataType and are automatically populated with data values referenced by PDS.TableName, PDS.FieldName and user's RPD.Id. 
- JSON import file allows transfer of personal data from another website. It contains a collection of fields corresponding to PDS records. They are named according to the PDS.DisplayName and have their data type defined by PDS.DataType, but the data values are empty. It is the user's responsibility to populate the data values with appropriate data from another website. However, a utility could be provided which allows the JSON fields to be mapped to fields in the source website's database so the data values could be inserted automatically. 

Note: The user's Data Subject Report gives further details about the nature of the data being transferred.  

### Communication with the Data Controller

Users may need to communicate with the Data Controller for a variety of reasons. This can be implemented by providing an email link with appropriate subject line and sections of information within the email body text. The following types of such email links are envisaged:  

- Reporting defects
- Making a complaint
- Asking for human review of an automated decision
- Any other issue

The Data Controller will need to implement a system for recording receipt of such emails as well as actions taken in response. 

### Report Generation - Acceptance of Terms and Conditions

Create a HTML page containing the following information related to the user's Registration Personal Data (RPD) record:

```
- Title = Terms and Conditions Acceptance Report for RDP.Name generated at [current date and time]
- for each record in UTA table where UTA.RpdID == RPD.Id SORT by  WST.Accepted 
   - find WST record where WST.ID == UTA.WstID
   - display:  WST.Name (with link to display terms and conditions), WST.Accepted, WST.Revoked
   
```

### Report Generation - Data Subject Report

Create a HTML page containing the following information related to the user's Registration Personal Data (RPD) record:

```
- Title = Data Subject Report for RDP.Name generated at [current date and time]
- Terms and Conditions Section
  - display WST.Title and provide link to user's Terms and Conditions where WST.UrdID == RPD.UrdID
- Data Descriptions Section
  - for each record in DCD Table
    - display: DisplayName, Details
- Personal Data Processing Section
  - display: RPD.EmailAddress, RPD.EmailConfirmed, RPD.Name, RPD.UserName, RPD.ChildFlag, RPD.StopComms, RPD.RestrictProc, RPD.LastLogin, RPD.LoginCount. RDP.Created, RDP.LastUpdate, RDP.NextUpdate, RDP.Source
  - find URD record where URD.ID == RPD.UrdId
    - display URD.Name, URD.Purpose, URD.Description
  - for each record in RXP Table where RXP.UrdID == RPD.UrdID
    - find FDP record where FDP.Id == RXP.FdpID
    - display: FDP.Name, FDP.ProcessingBasis, FDP.ProcessingPurpose, FDP.ConsentType, FDP.ConsentRefusal, FDP.ProcType
    - for each record EDT Table where EDT.FdpID == FDP.Id
      - display: EDT.TransferFlag, EDT.name, EDT.address, EDT.country code, EDT.details
    - for each record in RXP Table where RXP.FdpID == FDP.Id
      - find URD record where URD.Id == RXP.UrdID and URD.Status is published
      - display: URD.Name, URD.Purpose, URD.Description
    - for each record in DXP Table where DXP.FdpID == FDP.Id
      - find PDS record where PDS.Id == DXP.PdsID and PDS.Status is published
      - lookup record from PDS.TableName, PDS.FieldName record.RpdID = RPD.Id
      - display: PDS.DisplayName, record.Value, record.Created, record.LastUpdate, record.NextUpdate, record.Source
      - display: PDS.DataType, PDS.DataCategory, PDS.UserUpdate, PDS.Sources, PDS.StorageProtection, PDS.StorageArchiving, PDS.StorageDuration, PDS.StorageJustification
    - for each record in CXP Table where CXP.FpdID == FDP.Id AND CXP.RpdID == RPD.Id SORT BY CXP.GrantDate
      - display CXP.ConsentType, CXP.GrantDate, CXP.RevokeDate
``` 
Note: The descriptions of flags and codes given in [DTD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#data-type-details-dtd-table) and [PDF](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#personal-data-flags-pdf-table) tables are given in the report rather than the integer values. 

### Report Generation - Automated Decision Making Report

Create a HTML page containing the same information related to the user's Registration Personal Data (RPD) record as the Data Subject Report except:

```
- Title = Automated Decision Processing Report for RDP.Name generated at [current date and time] 
 Personal Data Processing Section
  - for each record in RXP Table where RXP.UrdID == RPD.UrdID AND FDP.ProcType == Auto-decision processing
    - find FDP record where FDP.Id == RXP.FdpID 
``` 

### Report Generation - Account deletion

Create a HTML page containing the following information related to the user's Registration Personal Data (RPD) record, then suggest user prints a copy of the report for their records
```
- Title = Account Deletion Report for RDP.Name generated at [current date and time]
- Data Descriptions Section
  - for each record in DCD Table
    - display: DisplayName, Details
- Personal Data Processing Section
  - for each record in RXP Table where RXP.UrdID == RPD.UrdID 
    - find FDP record where FDP.Id == RXP.FdpID
    - display: FDP.Name, FDP.ProcessingBasis, FDP.ProcessingPurpose, FDP.ConsentType, FDP.ConsentRefusal, FDP.ProcType
    - for each record in DXP Table where DXP.FdpID == FDP.Id
      - find PDS record where PDS.Id == DXP.PdsID and PDS.Status is published
      - lookup record from PDS.TableName, PDS.FieldName, record.RpdID = RPD.Id
      - set 
        - record.Value = random value;
        - record.Created = 1/1/1970
        - record.LastUpdate = 1/1/1970
        - record.NextUpdate = 1/1/1970
        - record.Source = Ghost
      - display: PDS.DisplayName, record.Value = XXX
      - display: PDS.DataType, PDS.DataCategory 
``` 

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Account Settings](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Account-Settings-for-WISA-Core-2.0)

