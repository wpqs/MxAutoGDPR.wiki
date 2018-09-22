# What is required

- Registration of users assigned special roles

  - **[Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages)** - rights to create, edit and delete records in the **URD Table**
  - **[Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages)** - rights needed to fulfil the duties of a Data Controller

- Registration of all users

  - Confirmation that user is an adult (16 years or older) - needed as any consent needs to be obtained from an adult. GDPR 
does not require the website verify that the user is telling the truth, so a simple declaration is acceptable.
  - User's email address - needed to send notifications, for example, about a data breach
  - User's full name - needed to make a legal agreement, for example acceptance of terms and conditions
  - User's nick-name - needed so users can keep their real name hidden from other users
  - Flags - needed so user can control processing
    - stop sending all communications to user (exceptions in the case of a data breach or other serious matter)
    - restrict processing for the user
  - Record website usage - needed to decide whether data should be deleted as it is no longer required
    - date of registration
    - date user last checked their data and authorized its retention (data update)
    - date user next needs to perform a data update
    - last date user logged-in
    - number of log-ins since last data update
  - Record user's consent to the website's current terms and conditions - basis for legal processing
  - Record source of record data, or particular fields. For example 'name' might obtained from Google - needed to produce a data subject report for the user   
  
# How the requirements can be met

- Special users
  - **[Admin](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages)** - admin role is predefined in [URD Table](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#user-role-definition-urd-table) and a user registering with a predefined email (admin@mysite.com) is automatically given this role. 
  - **[Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages)** - user assigned Data Controller role by admin.  

- All Users
  - Checkbox to confirm the user is an adult
    - Do not allow users < 16 years old to register. Alternatively, suggest that they use a parent's registration / login.
  - User automatically assigned [Standard role](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages)
  - [optional] dropdown list with collection of latest T&C for different purposes and services - see [WST](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#website-terms-wst-table)
  - Checkbox to confirm acceptance of selected Terms and Conditions
    - provide link to website's [Terms and Conditions](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page)
  - Create a record for the [RPD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#registration-personal-data-rpd-table) table from data provided by registration page, particularly
    - Email address: user's email address - unique (string)
    - Email confirmed: 0=not confirmed, 1=confirmed (int in PDF)
    - Name: Users first and last names (strings)
    - User name: user's nick-name on the website (string)
    - ChildFlag: 1=user < 16 years old, else 0 (int in PDF)
    - StopComms: set 0
    - RestrictProc: set 0
    - LastLogin: current date
    - LoginCount: 0 
    - AccountDeleted: set 01/01/1970
    - URDId: set as 'standard user'
    - ConsentType: explicitly given - user checks box 'accept T&C' with link to terms and conditions page 
    - Public Fields: nick-name
    - Created: current date  
    - Next Update: obtain from _storage duration_ field of PDS Table for RDP table record corresponding to Email address (or Name, nick-name)
    - Source: semi-colon separated list of field names - i.e. Email address=[XXX];Name=[XXX];Nick-name=[XXX] where XXX is name of an external provider like Google.com. Leave blank if information is supplied by user (default)
  - Create a record for the UTA table 
    - Date - current date
    - RpdID - user's RPD ID
    - WstId - latest record in Website Terms table

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Registration](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Registration-for-WISA-Core-2.0)