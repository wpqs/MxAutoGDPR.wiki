# What is required

- Validation of user against supplied credentials (password, or external auth) - needed to confirm identity of user
- Access to website pages containing personal data is restricted to the owner of the data and other roles with access rights as detailed in the Terms and Conditions - needed to secure user data.
- Ask users to check and confirm need for their personal data (update) to be stored again when its use period has expired - needed to implement requirement for deleting data after it is no longer required (PDS:storage duration)

# How the requirements can be met

- Login page with processing to
  - validate the user against supplied credentials
  - update users RPD record with date of last login, increment login count
  - redirect users to the account setting page - update data if RDP:NextUpdate <= last login
  
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Login](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Login-for-WISA-Core-2.0)