# What is required

Programming support for GDPR implementation

# How the requirements can be met

### IsProcAllowed
Function passed user's RPD.RestrictProc and a feature name returns true only if the feature is allowed for the user

### IsStopComms
Function passed user's RPD.StopComms and returns true only if the user has elected to receive communications from the website (default). However, important communications like a data breach are sent regardless.

### IsConsentGiven

Function is passed the Feature Processing Details (FPD) record and User's RPD.Id so it can return true or false depending on the Consent values found in matching CXP records. 
```
- list CXP record SORT by CXP.GrantDate
    - where CXP.RpdID == RPD.Id AND CXP.FpdID == FPD.Id
    - where CXP.ConsentType == FPD.ConsentType
    - where CXP.GrantDate later than CXP.RevokeDate
- if CXP record found 
    - return true
- else
    - return false
```

### ForceLogoff
Function is passed URD.Id of the roles who need force logoff. A list of users with this role who are logged-on (SignalR subscribers) is prepared and a message is sent to each advising log-off within a specified period. After this period expires all users still logged-on are logged-off. 

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Help Functions](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Helper-Functions-for-WISA-Core-2.0)