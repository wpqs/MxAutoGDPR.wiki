# What is required

Whilst not specifically required by GDPR, the assignment of roles to users facilitates implementation. A particular role is needed for user(s) who are responsible for setting and changing the roles of other users where this is not done automatically during registration. In addition there needs to be mechanism for creating user roles as well as editing and deleting them.

GDPR suggests that users who do not accept all terms should be given alternatives with a corresponding reduction in services rather than taking an all or nothing approach. One way of implementing this requirement is to associate a particular role with a given collection of services. The Data Controller would then be responsible for defining such collections of services and naming the corresponding role as well as its purpose so it could be created by the Admin user as described below. In addition the Data Controller would need to create different terms and conditions specific to each role to provide a legal basis for the provision of its services.

# How the requirements can be met

### Creating predefined roles

A number of predefined roles are automatically created for the website:

- **admin:** a user with website admin responsibilities and associated rights  
- **[controller](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages):** a user with website GDPR data controller responsibilities and associated rights
- **standard:** a user who is not concerned with website management
- **system:** This role is just a placeholder for internal system processing - i.e. processing that is not initiated by a user.
- **guest:** someone who visits the website, but has not logged-in. This role is just a placeholder as users who are not logged-in do not have a role.

### Creating new roles

When a user registers with a predefined email address (admin@mysite.com) then the account is automatically given admin role will the following features:
- **Admin Pages and associated menus are only accessible to users with Admin role**
  - Creating, Viewing, Editing and Deleting records in the [URD](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables#user-role-definition-urd-table) Table, though predefined roles cannot be deleted.
  - Searching for a user by email address to view, edit or add role

### Assigning a User to a Role

- Prepare an update list
```
- Get a list of GDP or SPD tables from PDS table
```

### Notes

1. A registered user of the website may have only one role, though certain roles might be a combination of other roles. The standard role is automatically assigned to a user upon registration.
2. A user can elect to change roles so long as the new role has the same URD.Code. Changing role involves a user accepting different terms and conditions as defined by the WST.UrdID. Typically this means accepting a different set of Features as defined by the collection of records in the RXP table sharing the same RXP.UrdID. Therefore a user might change roles to avoid the processing of certain personal data as defined by the collection of records with the same DXP.FdpID value, but different DXP.PdsID values.

# Reference Implementations

- [ WISA Core 2.0 MVC Integration of Admin Pages](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Admin-Pages-for-WISA-Core-2.0)
