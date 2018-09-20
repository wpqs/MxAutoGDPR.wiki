# What is required

Programming support for GDPR implementation

# How the requirements can be met

* **IsProcAllowed** Function passed user's RPD.RestrictProc or RPD.StopComms and a feature name returns true only if the feature is allowed for the user
* **IsConsentGiven** Function is passed the GPD.ConsentType, SPD.ConsentType or RDP.ConsentType as well as the FPD.Id,  the user's URD.Id and the PDS.Id of the personal data being processed. It returns true or false depending on the Consent values found in matching DXP and RXP record are compatible with the data's ConsentType.

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Help Functions](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Helper-Functions-for-WISA-Core-2.0)