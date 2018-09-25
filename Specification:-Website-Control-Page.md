# What is required

* Data Controller or Admin needs to have operational control of the website, specifically:

- Prevent user login
- Logoff all users
- Shutdown of database server and presentation of alternative home page
- Complete shutdown

# How the requirements can be met

### Prevent user login

Data Controller and Admin have access to Website Control menu/pages allowing:

```
- disable/enable user login for certain roles
```

### Logoff all users

Data Controller and Admin have access to Website Control menu/pages allowing selection of roles and action:

- [ForceLogoff](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions#forcelogoff)

### Shutdown of database server and presentation of alternative home page

Data Controller and Admin have access to the Portal hosting the WebApp and Database allowing:

```
- Switch to alternative host WebApp server and database server
```

### Complete shutdown

Data Controller and Admin have access to the Portal hosting the WebApp and Database allowing:

```
- Shutdown host WebApp server and database server
```
  
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Website Control](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Website-Control-for-WISA-Core-2.0)