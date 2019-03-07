# Welcome to MxAutoGDPR

The European Union (EU) [General Data Protection Regulations](https://gdpr-info.eu) (GDPR) apply to almost everyone developing or operating a website used by people in the EU. If you are selling good or services from such a website then these regulations apply even if you're not located in the EU. The fines for flouting the regulations can be 
substantial; 10 Million EUR, or 2% of total worldwide turnover.

This project aims to help micro and small development shops building websites comply with GDPR and similar regulations (like [Cookie Law](https://github.com/wpqs/MxAutoGDPR/wiki/Backgroud:-Cookie-Law)) by providing information as well as reference implementations on a variety of technology stacks. It might also prove a useful resource for larger organisations by helping to clarify the essential requirements for GDPR and encouraging the dissemination of knowledge. 

### Disclaimer

The content of this project does not constitute any form of professional advice. It is intended only to raise awareness of some, but not all, of the issues you need to discuss with appropriate professionals before implementing your software. The information is provided as a public benefit without charge and seeks to stimulate debate.

## Discussions and information about GDPR

- [Latest News](https://github.com/wpqs/GDPR-Samples/wiki/Discussion:-Latest-News)
- [Useful Articles](https://github.com/wpqs/GDPR-Samples/wiki/Discussion:-Articles)
- [Important Legal Cases](https://github.com/wpqs/GDPR-Samples/wiki/Discussion:-Legal-Cases)
- [Forums and General Information](https://github.com/wpqs/GDPR-Samples/wiki/Discussion:-Forums)

## Supported Technology Stacks

- [Windows, IIS, SQL Server, ASP.NET Core 2.0 MVC](https://github.com/wpqs/GDPR-Samples/wiki/Stacks:-WISA-Core20)

## Background information about GDPR
- [Scope of GDPR](https://github.com/wpqs/GDPR-Samples/wiki/Backgroud:-Scope-of-GDPR)
- [What is personal data?](https://github.com/wpqs/GDPR-Samples/wiki/Background:-What-is-personal-data%3F) 
- [What are the rights of Data Subjects?](https://github.com/wpqs/GDPR-Samples/wiki/Background:-What-are-Rights-of-Data-Subjects%3F) 
- [Lawful processing of personal data](https://github.com/wpqs/GDPR-Samples/wiki/Background:-Lawful-Processing-of-Personal-Data) 
- Roles and Responsibilities
  - [Data Controller](https://github.com/wpqs/GDPR-Samples/wiki/Background:-Roles-and-Responsibilities-of-Controllers) 
  - [Data Processor](https://github.com/wpqs/GDPR-Samples/wiki/Background:-Roles-and-Responsibilities-of-Processors)

## Key GDPR Requirements
These requirements assume you are determining the purposes and means of processing and there is no written contract defining your role as a Data Processor. Therefore you are acting as a Data Controller.
  
- Lawful processing of personal data - [GDPR Article 5](https://gdpr-info.eu/art-5-gdpr/)
- Automated individual decision-making, including profiling - [GDPR Article 22](https://gdpr-info.eu/art-22-gdpr/) 
- Provision of Security for personal data - [GDPR Article 32](https://gdpr-info.eu/art-32-gdpr/)
- Obtaining consent from a Data Subject [GDPR Article 7](https://gdpr-info.eu/art-7-gdpr/) and [8](https://gdpr-info.eu/art-8-gdpr/)
  - It should be as easy to revoke consent as give it
  - Website terms must be presented in way that makes them easily accessible and use clear and plain language  
  - Consent must freely given and informed. Any decision to deny consent for the storage and processing of personal data should not prevent access to services that do not require such data. 
- Rights of Data Subjects
  - Access to their personal data (Data Subject Report) - [GDPR Article 12](https://gdpr-info.eu/art-12-gdpr/), [13](https://gdpr-info.eu/art-13-gdpr/), [15](https://gdpr-info.eu/art-15-gdpr/) 
  - Rectification of incorrect personal data - [GDPR Article 16](https://gdpr-info.eu/art-16-gdpr/)
  - Erasure of personal data (Right to be Forgotten) - [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/)
  - Restrict the processing of personal data - [GDPR Article 18](https://gdpr-info.eu/art-18-gdpr/)
  - Restrict communications from the website - 
  - Portability of personal data - [GDPR Article 20](https://gdpr-info.eu/art-20-gdpr/)
- Responsibilities of a Data Controller - [GDPR Article 24](https://gdpr-info.eu/art-24-gdpr/)
  - Need to keep records of processing activities [GDPR Article 30](https://gdpr-info.eu/art-30-gdpr/)
  - Data Protection Impact Assessments - [GDPR Article 35](https://gdpr-info.eu/art-35-gdpr/)
  - Notification of Data Subjects about data breaches - [GDPR Article 34](https://gdpr-info.eu/art-34-gdpr/)
  - Ensure regular testing, assessing, evaluating and improving the effectiveness of technical and organisational measure to ensure the security of processing - [GDPR Article 32](https://gdpr-info.eu/art-32-gdpr/)
 
## Implementation of GDPR Requirements

Documentation useful to help demonstrate compliance with the responsibilities of a Data Controller
  - [Design Documentation](https://github.com/wpqs/GDPR-Samples/wiki/Documentation:-Design-aspects-of-GDPR)
  - [Operating Documentation](https://github.com/wpqs/GDPR-Samples/wiki/Documentation:-Operational-aspects-of-GDPR)
  - [Code of Conduct](https://github.com/wpqs/GDPR-Samples/wiki/Documentation:-Code-of-Conduct)  

Website features that help demonstrate compliance with GDPR 
   - [Helper Functions](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Helper-Functions)
   - [Database Tables](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Database-Tables)
   - [Admin pages](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Admin-Pages)
   - [Terms & Conditions page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Terms-and-Conditions-Page)
     - provide specific section for GDPR
     - Rights of the Data Subject and how they are upheld by the website
     - How make a complaint to Data Controller or Supervisory Authority
     - List categories of personal data together with description
     - How to 
       - obtain, change or delete personal data
       - change inaccurate personal data or delete it
       - change who has access to your personal data
       - generate a data subject request 
       - request a review of automated decision  
       - request stop of communications
       - request restriction of processing
       - revoke consent  
       - delete your account - what is not deleted
     - General details about the security for personal data
       - categories of personal data that are encrypted, pseudonymised, minimised, etc
       - mechanisms implemented to ensure personal data kept confidential
       - mechanisms to ensure the availability of the website, restore data, etc 
     - Contact details for the Data Controller
     - Where processing is done
   - [Registration](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Registration)
     - Registration of key users; Admin, Data Controller
     - Obtaining basic personal data about a user - going beyond cookie consent
     - Confirmation that user is an adult (16 years or older)
   - [Login](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Login)
     - Asking users to check and update their personal data when its use period has expired
   - [Account Settings Page](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Account-Settings)
     - Adding, deleting or changing personal data
     - Restricting the processing of personal data
     - Restricting communications from the website
     - Revoking consents
     - Settings to control visibility of personal data to others (default private) 
     - Importing and exporting your personal data
     - Sending requests to the Data Controller
        - Asking for human review of an automated decision 
     - Report Generation
       - Data Subject Report
       - Automated Decision Making Report
     - Account deletion
     - Reporting defects
   - [Data Controller pages](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Data-Controller-Pages)
     - Creating, viewing, editing and deleting GDPR Tables; PDS, DTD, DCD, PDF, WST, ADP
     - Shutting down the website or restricting services
     - Sending email notifications to Data Subjects (individual, categories or all)
       - Change in Terms & Conditions
       - Change in details about their personal data (time before expiry, transfers, etc)
       - Proposed change in purposes for which the personal data was collected or way it is processed
       - Notification of a Data Breach

## Key Cookie Requirements

According to the UK Regulator ([ICO](https://ico.org.uk/for-organisations/guide-to-pecr/cookies-and-similar-technologies/)) the requirements for compliance with the [law relating to Cookies](https://github.com/wpqs/AutoGDPR/wiki/Backgroud:-Cookie-Law) are:

* tell people the cookies are there;
* explain what the cookies are doing and why; and
* get the person’s consent to store a cookie on their device.

As long as you do this the first time you set cookies, you do not have to repeat it every time the same person visits your website. However, bear in mind that devices may be used by different people. If there is likely to be more than one user, you may want to consider repeating this process at suitable intervals.

_Note 1: Article 5(3) of the [EU Directive 2009/136/EC Amending Directive 2002/58/EC on privacy and electronic communications](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32009L0136) as enacted into English Law by Article 6 of [The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made) applies to the use of electronic communications networks to store information or to gain access to information stored in the terminal equipment of a subscriber or user. Therefore this regulation applies not just to cookies stored on computers, but also any similar technologies – such as Local Shared Objects (sometimes called Flash cookies) and other types of devices including smartphones, tablets and smart TVs. It also provides protection for users against spyware or any other covert surveillance software being downloaded onto their device(s)  without their consent._

_Note 2: Other EU member states have similar legislation to the UK in respect of Article 5(3) of EU Directive 2009/136/EC._

## Implementation of Cookie Requirements

Website features that help demonstrate compliance with Cookie requirements:

- Notice and obtaining [Cookie Consent](https://github.com/wpqs/AutoGDPR/wiki/Specification:-Cookie-Consent)
- Implementing [Cookie Information Page](https://github.com/wpqs/AutoGDPR/wiki/Specification:-Cookie-Information-Page)
- Revoking Consent and [Cookie Management](https://github.com/wpqs/AutoGDPR/wiki/Specification:-Cookie-Management)

## Sources of information 

### About GDPR

-  The EU General Data Protection Regulations 2016/679 (currently version of the OJ L 119, 04.05.2016; cor. OJ L 127, 23.5.2018) are available from the [GDPR website](https://gdpr-info.eu). 
- [UK Data Protection Act 2018](http://www.legislation.gov.uk/ukpga/2018/12/pdfs/ukpga_20180012_en.pdf) providing the implementation of GDPR in English law.
- [Information Commissioner's Office(ICO) guide to GDPR](https://ico.org.uk/for-organisations/guide-to-the-general-data-protection-regulation-gdpr/). The ICO is the UK Supervisory Authority; the independent public authority established by a Member State pursuant to [GDPR Article 51](https://gdpr-info.eu/art-51-gdpr/)
- [Guidelines on Automated Individual decision-making and Profiling](https://ec.europa.eu/newsroom/article29/item-detail.cfm?item_id=612053). The GDPR introduces new provisions to address the risks arising from profiling and automated decision-making, notably, but not limited to, privacy. The purpose of these guidelines is to clarify those provisions.
- [Privacy by design](https://en.wikipedia.org/wiki/Privacy_by_design) an approach whereby privacy and data protection compliance is designed into systems right from the start, rather than being bolted on afterwards or ignored
- [Slave to the Algorithm? Why a 'Right to an Explanation' Is Probably Not the Remedy You Are Looking For](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2972855)
- [Privacy Shield Framework](https://www.privacyshield.gov) - Privacy Shield Frameworks were designed to provide companies on both sides of the Atlantic with a mechanism to comply with data protection requirements when transferring personal data from the European Union and Switzerland to the United States in support of transatlantic commerce.

### Regulations related to GDPR - Cookies

- [EU Directive 2002/58/EC on privaty and electronic communications](https://eur-lex.europa.eu/LexUriServ/LexUriServ.do?uri=CELEX:32002L0058:EN:HTML) - introduces legislation about information stored on a user's computer
- [UK The Privacy and Electronic Communications (EC Directive) Regulations 2003](https://www.legislation.gov.uk/uksi/2003/2426/contents/made) implementation of EU Directive 2002/58/EC on privaty and electronic communications (PECR) into English law. 
- [EU Directive 2009/136/EC Amending Directive 2002/58/EC on privacy and electronic communications](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32009L0136) - update of 2002/58/EC to provide more explicit consumer protection in respect of Cookies stored on their computers 
- [UK The Privacy and Electronic Communications (EC Directive) (Amendment) Regulations 2011](http://www.legislation.gov.uk/uksi/2011/1208/contents/made) amendment to 2003 PECR to provide compliance with U Directive 2009/136/EC
- [Guide to PECR for Cookies and Similar Technologies](https://ico.org.uk/for-organisations/guide-to-pecr/cookies-and-similar-technologies/) guidance from the UK regulator for compliance with PECR
- [Optanon Cookie Website](https://www.cookielaw.org/the-cookie-law/) provides a commercial service for the implementation of the EU Cookie Law on websites, but also gives much helpful information 
- [EU Internet Handbook - Cookies](http://ec.europa.eu/ipg/basics/legal/cookies/index_en.htm) information about Cookies and advice about implementation including sample Javascript to display an appropriate banner.







