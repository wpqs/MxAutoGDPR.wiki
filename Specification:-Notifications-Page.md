# What is required

* Data Controller needs to provide some notification to some or all users at next login. For example advise of specific changes made to PDS and what the user needs to do (review Data Subject Report and accept, or delete account, or select T&C with restricted services)

# How the requirements can be met

- Creation of a notification
  - Text pasted into an edit field
  - Edit field saved in BLOB
  - Save BLOB reference as URL
  - Create email content (From: Data Controller's RPD.Email, subject: BLOB header, body: BLOB text)

- Selection of users who need to be notified about something 
  - Query RPD and other tables to create a list of RPD records 

- Process notification
```
- foreach record in list of RPD records
  - record.UpdateFlag = 1xxx - notification pending 
  - record.NotificationURL - URL containing content to display in notification
  - create email from email content and send to record.Email
```

- Checking of RPD.UpdateFlag at Login triggers redirection of user to notification page

- Notification page
  - Display content given by RDP.NotificationURL in page body
  - Reset UpdateFlag = 0xxx 
  
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Notifications](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Notifications-for-WISA-Core-2.0)