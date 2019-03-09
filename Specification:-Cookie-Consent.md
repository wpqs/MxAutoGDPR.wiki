see also [Implementing Cookie Information Page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page) and [Revoking Consent and Cookie Management](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Management)

# What is required

A reasonable interpretation of EU Regulations ([Cookie law](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law)) is that someone should not use an electronic communications networks to store or access information on someone else's device unless that person  is given a) clear and comprehensive details about the purposes of the storage of, or access to, that information b) an opportunity to give consent or refuse such storage or access. However, consent once given does not need to be obtained again for subsequent occasions when the information is stored or accessed. Furthermore the regulations do not specifically provide for later withdrawal of such consent.

_Note: In the UK the EU regulations in respect of Cookies has been enacted into law by Article 6 of the [Privacy and Electronic Communications (EC Directive) Regulations 2003](https://www.legislation.gov.uk/uksi/2003/2426/regulation/6/made) as amended by [The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made)_

### Storage of Cookies

The legislation just refers to the storage of information on a user's device without qualifying whether such storage is temporary or permanent. It seems clear that the intent is to provide consumer protection for information stored which persists after the completion of a communication session over some form of digital network. Therefore it would seem that consent is only required for Permanent Cookies as defined by the [Firefox Browser documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies), though it might be argued that the regulations cover information stored by a browser in volatile  memory (RAM) as well as in more durable forms of memory such as a magnetic hard disk.

_Note: When users are engaging in multiple communication sessions with different websites at the same time it should not be possible for one website to access information in first-party cookies stored by another website unless there is an explicit agreement between them._

### Cookies containing sensitive personal information

When the information stored or accessed contains personal details then [General Data Protection Regulations 2016/679](https://gdpr-info.eu) also apply. This means that there is a much higher bar for compliance particularly in areas such as obtaining informed consent and allowing users to delete their information. However, Cookies inherently lack the security required by GDPR for the storage of sensitive personal information. Therefore in a well-designed system the consent required for Cookies can be met explicitly or implicitly as described below.  

### Explicit Consent

The requirement to obtain consent from a user for the storage or access of Cookies on their device is most clearly satisfied by presenting a banner or similar mechanism when the user first visits your website. This banner should:

1. inform the user about the use of Cookies on your website
2. allow the user to discover details about exactly what information was being stored or accessed and why (see [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page))
3. seek consent by requiring the user to take some explicit action like clicking an 'accept' button. 

_Note: The requirement for a user to refuse your website permission to store or access Cookies on their machine can be satisfied without the need for a 'Refuse' button on the banner by giving instructions in the [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page) for closing the browser without storing any Cookies on their device._

Obtaining explicit consent to use Cookies in this way comes with a number of challenges:

* The banner may present a barrier which discourages people from exploring your website
* It may be difficult to determine whether someone is visiting your website for the first time or revisiting after previously granting consent, particularly if the device is used by more than one person. Therefore the banner might display unnecessarily adding to the impediment it presents.
* The right to refuse implies that cookies should not be used before the banner is presented. This means that parts of your website may need to be accessible without the need to use Cookies (for example the [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page)) whilst other parts should not be accessible without consent being obtained.

### Implicit Consent

The law regarding the nature of the consent is open to interpretation. Indeed, as the [ICO Guidance](https://ico.org.uk/for-organisations/guide-to-pecr/cookies-and-similar-technologies/) acknowledges, the case for obtaining explicit consent diminishes as people become more accustomed and knowledgeable about the use of Cookies on most of the websites they visit. This is because users can be expected to know that visiting almost any website will result in information being stored on their computer as Cookies which are subsequently accessible during visits to the same or other websites. It seems reasonable to make such an assumption in the case of websites providing highly technical content, such as a Blog about building websites.  

It could argued that consent is implicitly obtained from a user simply by him or her visiting the website. Furthermore the opportunity to refuse to the storage or access to such Cookies exists in terms of the choice not to visit the website. The weakness of such an argument lies in its effectively barring from the internet anyone who refuses to allow the storage or access of Cookies on their device. This conflicts with the more fundamental rights of EU citizens to obtain services which play an essential part of modern-day life, though the existence of browser controls which prevent the permanent storage of all cookies except those exempt from the requirement for consent does mitigate such concerns.  

_Note: Even if implicit consent is considered sufficient a website would still need to provide a readily accessible [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page) in order to comply with the requirement to provide information about Cookie use. The prominence given to the existence of such a page serves to make people using website aware that Cookies are being used and by continuing to use the website they have given implicit consent._

### Exemptions to the requirement for consent

EU Regulations contain a number of exceptions to the requirement for a user to provide consent either explicitly or implicitly. For example, it could be argued that a website that just stored a cookie in order allow the establishment of a session for a series of transactions with a given user was such an exception as its sole purpose is carrying out the transmission of a communication over an electronic communications network - see [2009/136/EC 25 Nov 2009 Amending Directive 2002/58/EC, Article 5(3)](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law#article-53-shall-be-replaced-by-the-following)

# How the requirements can be met

The requirement can be satisfied in three ways:

### Exemption

* In the case of Cookies not permanently stored or used only for establishing communication over the internet then there is no legal requirement to obtain consent for Cookie use, or provide any information about them including notification of their use.

### Implicit Consent

* In the case of a website targeting users who can reasonably be expected to know about Cookies it may be sufficient to simply by put a link to your [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page) in a place where users would expect to find such a notice, like in the page footer. In this way you are telling people that your website is using Cookies as well providing information about them and relying on consent implied by their continuing use of your website.

_Note: For websites under the jurisdiction of the [ICO](https://ico.org.uk) (UK Regulator) it is unlikely that any complaint about your reliance on implicit consent would result in much more than [a notice being issued](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law#enforcement-and-penalties) demanding that in future you obtain explicit consent for Cookie use. Indeed the ICO website itself stores permanent Cookies on your device without first obtaining explicit consent (checked 9th April 19)._

### Explicit Consent

* The typical way of obtaining explicit consent for the use of Cookies is displaying some sort of banner when people visit your website for the first time giving notice that information will be stored on their device and directing them to your [Cookie Information page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page). In this way people can decide whether to agree to your use of cookies and what to do if they do not want your cookies stored on their device. If someone agrees to your use of cookies then you can create a permanent cookie on their device recording their consent so that the banner isn't displayed when that person visits your website in the future. An example of obtaining explicit cookie is given at the website [www.fitterwork.org](https://fitterworkuiwebapp.azurewebsites.net)

_Note: Obtaining explicit consent from the people visiting your website before storing Cookies on their devices does indicate your wish to be fair and transparent about the actions you are taking._

# Reference Implementations

### Explicit Consent

* [WISA Core 2.0 MVC - Integration of Cookie-Consent](https://github.com/wpqs/GDPR-Samples/wiki/Integration:-Cookie-Consent-for-WISA-Core-2.0)