see also specifications for [Cookie Consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent) and 
[Cookie Information Page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page) 

# What is required

A reasonable interpretation of EU Regulations ([Cookie law](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law)) is that someone should not use an electronic communications networks to store or access information on someone else's device unless that person  is given a) clear and comprehensive details about the purposes of the storage of, or access to, that information b) an opportunity to give consent or refuse such storage or access. However, consent once given does not need to be obtained again for subsequent occasions when the information is stored or accessed. Furthermore the regulations do not specifically provide for later withdrawal of such consent. 

_Note: In the UK the EU regulations in respect of Cookies has been enacted into law by Article 6 of the [Privacy and Electronic Communications (EC Directive) Regulations 2003](https://www.legislation.gov.uk/uksi/2003/2426/regulation/6/made) as amended by [The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made)_

# How the requirements can be met

Seemingly there is no legal requirement for a website to allow its users to revoke their consent or otherwise manage the information stored in Cookies, unless the information contains sensitive personal details so is covered by GDPR (see [requirements for consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent#cookies-containing-sensitive-personal-information)). However, it seems reasonable for a website to provide the following features to a user regardless of any legal imperative:

* List the Cookies sent by the user's browser to the website in the [Management section](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page#cookie-management-section) of the Cookie Information Page. Categorised these Cookies by type in terms of being Essential and Non-Essential with Non-Essential Cookies being displayed in a form so they can be selected. 
* Create a handler for the form that deletes all the selected Non-Essential Cookies and stores a list of the deleted Non-Essential Cookies in a Cookie which is updated each time the handler is invoked.
* Use the list of deleted Non-Essential Cookies to ensure that the Cookies are not replaced and degrade the functionality provided to the user accordingly.

_Note: If user deletes the Cookie containing the list of deleted Non-Essential Cookies then subsequently they can be replaced and the functionality restored._
 
# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie-Management](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Management-for-WISA-Core-2.0)