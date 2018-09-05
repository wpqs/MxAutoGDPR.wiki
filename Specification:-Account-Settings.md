# What is required

- Data Update Processing from [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login)

 
# How the requirements can be met

- Prepare an update list
```
- Get a list of GDP or SPD tables from PDS table
  - foreach table in the list
    - Get a list of records in the table that reference the user's RDPId
      - foreach record in the list
        - if NextUpdate < RDP:LastLogin
          - add item to update list
            - get details from PDS about the record
            - add data from the record
            - add option to retain or delete the data
```
- Display the update list to the user
-     


- update RDP:NextUpdate so it is the earliest of all records in GDP or SPD tables as listed 

* Adding, deleting or changing personal data
* Restricting the processing of personal data
* Restricting communications from the website
* Revoking consents
* Settings to control visibility of personal data to others (default private)
* Importing and exporting your personal data
* Sending requests to the Data Controller 
* Asking for human review of an automated decision
* Report Generation 
* Data Subject Report
* Automated Decision Making Report
* Account deletion
* Reporting defects

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)

