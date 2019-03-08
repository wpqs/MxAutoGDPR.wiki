see also [Cookie Consent](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Consent) and [Revoking Consent and Cookie Management](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Management)

# What is required

A reasonable interpretation of EU Regulations ([Cookie law](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law)) is that someone should not use an electronic communications networks to store or access information on someone else's device unless that person  is given a) clear and comprehensive details about the purposes of the storage of, or access to, that information b) an opportunity to give consent or refuse such storage or access. However, consent once given does not need to be obtained again for subsequent occasions when the information is stored or accessed. Furthermore the regulations do not specifically provide for later withdrawal of such consent.

_Note: In the UK the EU regulations in respect of Cookies has been enacted into law by Article 6 of the [Privacy and Electronic Communications (EC Directive) Regulations 2003](https://www.legislation.gov.uk/uksi/2003/2426/regulation/6/made) as amended by [The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made)_


### Exemptions to the requirement to provide a cookie information page

EU Regulations contain a number of exceptions to the requirement for a user to be given details about the purpose of information stored on their device during a communications session over a digital network. For example, it could be argued that a website that just stored a cookie in order allow the establishment of a session for a series of transactions with a given user was such an exception as its sole purpose is carrying out the transmission of a communication over an electronic communications network - see 2009/136/EC 25 Nov 2009 Amending Directive 2002/58/EC, Article 5(3). Such an argument would be strengthened if the website only used Cookies that were deleted at the end of the communication session so lacked any permanence. 

# How the requirements can be met
Create a [Cookie Information Page](https://github.com/wpqs/MxAutoGDPR/blob/master/Src/WISA/GDPR-AspNetCore20/GDPRCore20WebApp/Views/Home/Cookies.cshtml)

# Reference Implementations

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)