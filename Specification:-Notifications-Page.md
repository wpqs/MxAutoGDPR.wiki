# What is required

* Data Controller needs to provide some notification to some or all users at next login

# How the requirements can be met

- Data Controller page allows selection of user whose RDP record will be updated
  - UpdateFlag = 1xxx - notification pending 
  - NotificationURL - URL containing content to display in notification
- Checking of UpdateFlag at Login triggers redirection of user to notification page
- Notification page
  - Display content given by NotificationURL in page body
  - Reset UpdateFlag = 0xxx 
  
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Notifications](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Notifications-for-WISA-Core-2.0)