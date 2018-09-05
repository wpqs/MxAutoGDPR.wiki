# What is required

- Confirmation that user is an adult (16 years or older) - needed as any consent needs to be obtained from an adult. GDPR does not require the website verify that the user is telling the truth, so a simple declaration is acceptable.
- User's email address - needed to send notifications, for example, about a data breach
- User's full name - needed to make a legal agreement, for example acceptance of terms and conditions
- User's nick-name - needed so users can keep their real name hidden from other users
- Flags for
  - stop sending all communications to user (exceptions in the case of a data breach or other serious matter)
  - restrict processing for the user
- Record website usage to decide whether data should be delete as it is no longer required
  - last date user logged-in
  - number of log-ins since user last checked their data and authorized its retention (update)
- Allow the user to 'delete' their account - needed to implement right to erasure [art 17](<https://gdpr-info.eu/art-17-gdpr/). However, the 
  
 

# How the requirements can be met

- Do not allow users < 16 years old to register. Alternatively, suggest that they use a parent's registration / login.
- Create a record for the RDA table

- Email address: user's email address - unique (string)
- Email confirmed: 0=not confirmed, 1=confirmed (int in PDF)
- Name: Users first and last names (strings)
- User name: user's nick-name on the website (string)
- ChildFlag: 1=user < 16 years old, else 0 (int in PDF)

- LastLogin: date of the user's last login
- LoginCount: number of logins since last update - see Standard GDPR fields
- AccountDeleted: date the user deleted his/her account - account is active if > 01/01/1970
- URDId: reference to user's role(s) (foreign key to URD record)
- Standard GDPR fields
  - ConsentType: (int in PDF) 
  - Public Fields: names of fields for which the user has granted public access (semicolon delimited)
  - Created: date the record was created
  - Last Update: date the user last updated or reviewed the record
  - Next Update: date the user is due to update or review the record
  - Source: where the data came from, if not the user (string)


# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)