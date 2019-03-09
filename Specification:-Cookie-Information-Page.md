see also specifications for [Cookie Consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent) and [Cookie Management](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Management)

# What is required

A reasonable interpretation of EU Regulations ([Cookie law](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law)) is that someone should not use an electronic communications networks to store or access information on someone else's device unless that person  is given a) clear and comprehensive details about the purposes of the storage of, or access to, that information b) an opportunity to give consent or refuse such storage or access. However, consent once given does not need to be obtained again for subsequent occasions when the information is stored or accessed. Furthermore the regulations do not specifically provide for later withdrawal of such consent.

_Note: In the UK the EU regulations in respect of Cookies has been enacted into law by Article 6 of the [Privacy and Electronic Communications (EC Directive) Regulations 2003](https://www.legislation.gov.uk/uksi/2003/2426/regulation/6/made) as amended by [The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made)_

### Informed Consent
The EU regulations do not specifically state that informed consent needs to be obtained from people visiting your website before information can be stored or accessed on their devices. However, it would seem reasonable to obtain such consent particularly  in cases when [explicit consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent#explicit-consent) is required. The practice of obtaining informed consent has its roots in healthcare, but is also applied to other situations in which agreement is required based upon a clear appreciation and understanding of the facts, implications, and consequences of an action. 

In the context of obtaining consent for the use of Cookies it would be prudent to provide some general information about Cookies as well as information about the types of Cookies used on your website. In this way people can be said to have an appreciation of the nature of Cookies as well as a clear understanding of the implications and consequences of granting consent. 

### Details about Cookies

Satisfying the EU regulations means providing clear and comprehensive details about the purposes of the storage of, or access to, information on a users device that results from visiting your website. This requirement may be met by:

* Listing all the Cookies that may be stored or accessed on a user's device.
* For each Cookie provide details of the type of cookie and its purpose in clear non-technical language.

### Cookie Agreement
The EU regulations do not require you to enter into a formal legal agreement with someone visiting your website in respect of storing or accessing information on their device, but it seems like a good idea to explain what you expect users to agree and what they can do if they choose not to agree. In this way clicking 'agree' on the [Cookie Consent Banner](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent#explicit-consent) gives a clear indication of accepting your terms.

### Cookie Management Section

Provide a section for [Cookie Management](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Management) if required.

### Exemptions to the requirement to provide a cookie information page

The same [exemptions for Cookie Consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent#exemptions-to-the-requirement-for-consent) also apply to the requirement for providing information about the Cookies people might have stored on their device as a consequence of visiting your website.

# How the requirements can be met
Create a [Cookie Information Page](https://github.com/wpqs/MxAutoGDPR/blob/master/Src/WISA/GDPR-AspNetCore20/GDPRCore20WebApp/Views/Home/Cookies.cshtml) and put a link to it in a place where users would expect to find such a notice, like in the page footer. The Cookie Information Page should contain the following minimum information: 

* Background information necessary to satisfy the need for informed consent
* Cookie Agreement to make clear what users are accepting and what they can do if they don't accept the agreement
* List of Cookie names used by your website classified by type and with details of each Cookie's purpose. 
 
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie Information Page](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-InformationPage-for-WISA-Core-2.0)