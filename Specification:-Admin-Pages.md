# What is required

A registered user of the website has one or more roles. A number of predefined roles are automatically created for the website:

- **admin:** a user with website admin responsibilities and associated rights  
- **[controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages):** a user with website GDPR data controller responsibilities and associated rights
- **standard:** a user who is not concerned with website management
- **guest:** someone who visits the website, but has not logged-in. This role is just a placeholder as users who are not logged-in do not have a role.

When a user registers with a predefined email address (admin@mysite.com) then the account is automatically given admin role. A user with the admin role is responsible for creating user roles as well as setting and changing the roles of other users.

# How the requirements can be met

- **Admin Pages and associated menus are only accessible to users with Admin role**
- Creating, Viewing, Editing and Deleting records in the GDPR URD Table
- Searching for a user by email address to view, edit or add role

# Reference Implementations

- [ WISA Core 2.0 MVC Integration of Admin Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Admin-Pages-for-WISA-Core-2.0)
