# What is required

- Allow the user to 'delete' their account - needed to implement right to erasure [art 17](https://gdpr-info.eu/art-17-gdpr/). 
- Periodic Data Update Processing from [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login) - needed so only required data is retained.
- Allow users to change [roles](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages) so that they can elect to get fewer service by undertaking fewer terms - needed to support GDPR suggestion that website should not adopt an all or nothing approach to accepting terms and conditions. 

 
# How the requirements can be met

### Deleting account

- RPD record (and other associated record) does not need to be deleted. It is enough to remove or randomise any data that might uniquely identify the user - i.e. full name, email address, nick-name. Special consideration needs to be given to any postings by the user that contain similar identifying information. Account deletion need to remove login rights (i.e. change role associated with the record to 'ghost')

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

### Accept changes to PDS

  - Display Data Subject Report
  - Display checkbox for acceptance
    - if change accepted then user's RDP:UpdateFlag=x0xxx
  

### Adding, deleting or changing personal data
### Restricting the processing of personal data
### Restricting communications from the website
### Revoking consents
### Settings to control visibility of personal data to others (default private)
### Importing and exporting your personal data
### Sending requests to the Data Controller 
### Asking for human review of an automated decision
### Report Generation 
- Data Subject Report
- Automated Decision Making Report
- Account deletion
- Reporting defects

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Account Settings](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Account-Settings-for-WISA-Core-2.0)

