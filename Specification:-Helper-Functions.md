# What is required

Programming support for GDPR implementation

# How the requirements can be met

* **IsProcAllowed** Function passed user's RPD.RestrictProc or RPD.StopComms and a feature name returns true only if the feature is allowed for the user
* **IsConsentGiven** Function is passed the PDS.Id and RDP.Id as well as the appropriate Feature Processing Details (FPD) record so it can return true or false depending on the Consent values found in matching DXP records. ???CHECK???

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Help Functions](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Helper-Functions-for-WISA-Core-2.0)