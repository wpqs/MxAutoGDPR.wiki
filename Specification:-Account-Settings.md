# What is required

- Periodic Data Update Processing from [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login)

 
# How the requirements can be met

### Periodic updating of user's personal data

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
            - add option to retain, edit or delete the data
```
- Display the update list to the user and allow selection of action; retain, edit or delete
- Process the actions
```
  - edit
    - update the record
  - retain or edit
      - LastUpdate = RDP:LastLogin
      - NextUpdate = RDP:LastLogin + item:PDS:Storage Duration
   - delete
     - Delete the record (or set RDPId reference to a ghost user)
```
- Set RDP:NextUpdate
```
- Get a list of GDP or SPD tables from PDS table
  - foreach table in the list
    - Get a list of records in the table that reference the user's RDPId
      - foreach record in the list
        - update RDP:NextUpdate so it is the earliest of all records in the list
```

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

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)

