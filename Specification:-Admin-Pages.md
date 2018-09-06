# What is required

Whilst not specifically required by GDPR, the assignment of roles to users facilitates implementation. A particular role is needed for user(s) who are responsible for setting and changing the roles of other users where this is not done automatically during registration. In addition there needs to be mechanism for creating user roles as well as editing and deleting them.

GDPR suggests that users who do not accept all terms should be given alternatives with corresponding reduction in services rather than an all or nothing approach. Therefore roles need to be associated with Terms and Conditions that service different purposes. The Data Controller is responsible for creating such different terms and conditions as well as defining their purpose in terms of associated services. The Admin user is just responsible for creating the corresponding roles.

# How the requirements can be met

A number of predefined roles are automatically created for the website:

- **admin:** a user with website admin responsibilities and associated rights  
- **[controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages):** a user with website GDPR data controller responsibilities and associated rights
- **standard:** a user who is not concerned with website management
- **guest:** someone who visits the website, but has not logged-in. This role is just a placeholder as users who are not logged-in do not have a role.

When a user registers with a predefined email address (admin@mysite.com) then the account is automatically given admin role will the following features:
- **Admin Pages and associated menus are only accessible to users with Admin role**
  - Creating, Viewing, Editing and Deleting records in the GDPR URD Table, though predefined roles cannot be deleted.
  - Searching for a user by email address to view, edit or add role

A registered user of the website has one or more roles. The standard role is automatically assigned to a user upon registration

# Reference Implementations

- [ WISA Core 2.0 MVC Integration of Admin Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Admin-Pages-for-WISA-Core-2.0)
