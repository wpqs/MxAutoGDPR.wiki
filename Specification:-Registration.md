# What is required

* Confirmation that user is an adult (16 years or older)

# How the requirements can be met


- Email address: user's email address - unique (string)
- Email confirmed: 0=not confirmed, 1=confirmed (int in PDF)
- Name: Users first and last names (strings)
- User name: user's nick-name on the website (string)
- ChildFlag: 1=user < 16 years old, else 0 (int in PDF)
- StopComms: 1=stop sending all communications to user (int in PDF)
- RestrictProc: 1=restricting processing for this user (int in PDF)
- LastLogin: date of the user's last login
- LoginCount: number of logins since last update - see Standard GDPR fields
- AccountDeleted: date the user deleted his/her account - account is active if > 01/01/1970
- URDId: reference to user's role(s) (foreign key to URD record)
- Standard GDPR fields
  - ConsentType: int in PDF) 
  - Public Fields: string with names of fields for which the user has granted public access (semicolon delimited)
  - Created: date the record was created
  - Last Update: date the user last updated or reviewed the record
  - Next Update: date the user is due to update or review the record
  - Source: where the data came from, if not the user (string)


# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)