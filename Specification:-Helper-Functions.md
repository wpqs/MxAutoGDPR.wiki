# What is required

Programming support for GDPR implementation

# How the requirements can be met

### IsProcAllowed
Function passed user's RPD.RestrictProc and a feature name returns true only if the feature is allowed for the user

### IsStopComms
Function passed user's RPD.StopComms and returns true only if the user has elected to receive communications from the website (default). However, important communications like a data breach are sent regardless.

### IsConsentGiven
Function is passed the GPD.ConsentType, SPD.ConsentType or RDP.ConsentType as well as the FPD.Id,  the user's URD.Id and the PDS.Id of the personal data being processed. It returns true or false depending on the Consent values found in matching DXP and RXP record are compatible with the data's ConsentType.
### ForceLogoff
Function is passed URD.Id of the roles who need force logoff. A list of users with this role who are logged-on (SignalR subscribers) is prepared and a message is sent to each advising log-off within a specified period. After this period expires all users still logged-on are logged-off. 

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Help Functions](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Helper-Functions-for-WISA-Core-2.0)