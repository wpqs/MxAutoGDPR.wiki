# What is required

### Role Creation and Assignment

Whilst not specifically required by GDPR, the assignment of roles to users facilitates implementation. A particular role is needed for user(s) who are responsible for setting and changing the roles of other users where this is not done automatically during registration. In addition there needs to be mechanism for creating user roles as well as editing and deleting them.

GDPR suggests that users who do not accept all terms should be given alternatives with a corresponding reduction in services rather than taking an all or nothing approach. One way of implementing this requirement is to associate a particular role with a given collection of services. The Data Controller would then be responsible for defining such collections of services and naming the corresponding role as well as its purpose so it could be created by the Admin user as described below. In addition the Data Controller would need to create different terms and conditions specific to each role to provide a legal basis for the provision of its services.

### Website Control

The Admin must be able to control the website in case of attacks and similar events

### Go Live Processing

The Admin is involved in enabling new features when a new version of the website is published

# How the requirements can be met

### Creating predefined roles

A number of predefined roles are automatically created for the website:

- **admin:** a user with website admin responsibilities and associated rights  
- **[controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages):** a user with website GDPR data controller responsibilities and associated rights
- **standard:** a user who is not concerned with website management
- **system:** This role is just a placeholder for internal system processing - i.e. processing that is not initiated by a user.
- **guest:** someone who visits the website, but has not logged-in. This role is just a placeholder as users who are not logged-in do not have a role.
- **ghost:** someone who has deleted their account. This role is just a placeholder as users whose account is deleted do not have access to the webiste.

### Creating new roles

When a user registers with a predefined email address (admin@mysite.com) then the account is automatically given admin role will the following features:
- **Admin Pages and associated menus are only accessible to users with Admin role**
  - Creating, Viewing, Editing and Deleting records in the [URD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#user-role-definition-urd-table) Table, though predefined roles cannot be deleted.
  - Searching for a user by email address to view, edit or add role

### Assigning a User to a Role

Performed from the Admin pages, or as part of [user registration](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration), or when a user changes roles using their [Account Settings](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Account-Settings#changing-roles). 

```
- find user's RPD record
- find user's current UTA record
  - where UTA.Accepted is later than UTA.Revoked
- set UTA.Revoked with current date (makes UTA.Accepted earlier than UTA.Revoked)
- set user's RPD.UrdId = new role
- set user's RPD.UpdateFlag = 0010
- force user to logoff so prompted to accept T&C for role at next login
``` 
### Website Control

- Implemented in the [Website Control Page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Website-Control-Page) accessed from menu item available only to users with Admin (or Data Controller) role.

### Go Live Processing

Settings PDS.Status, URD.Status, WST.Status, FPD.Status fields when the items have been implemented, tested and moved to production. It is envisioned that the developers will send a list of such items to the Admin as part of the release notes so the Admin can use the 'Go Live' page to:
``` 
- find the record
- update the record's Status field
``` 
Upon completion the Admin will inform the Data Controller that 'Go Live' processing is complete.

### Notes

1. A registered user of the website may have only one role, though certain roles might be a combination of other roles. The standard role is automatically assigned to a user upon registration.
2. The requirement for a Standard user to allow a defined group of other Standard users to view their personal data is discussed in [Account Settings](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Account-Settings#settings-to-control-storage-and-processing-of-personal-data). This need could be met by creating a role for such a group - i.e. UCL-IfWH group. However, given that many such groups are likely to be created, it may be better to create a GRP table and corresponding tables:
  - GXR table allowing a single user (RPD.Id) to belong to many groups and a single group to have many users.
  - GXP table allowing a single group (GRP.Id) to have multiple features (FPD) and a single feature to be shared by multiple groups.
 
# Reference Implementations

- [ WISA Core 2.1 MVC Integration of Admin Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Admin-Pages-for-WISA-Core-2.1)
