### Specifications:

* [Cookie Information Page](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Information-Page)

### Source Code:

* [Windows, IIS, SQL Server, ASP.NET Core 2.0 MVC](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20)


### Integration with ASP.NET MVC website:
1. Copy the following files from the [sample WebApp](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20/GDPRCore20WebApp) into the same folders in your project
* Views\Home\Cookies.cshtml
2. Create a list of the Cookies used by your website using your browser's development tools and classify them in terms of being Essential, Functional, Analytical and Advertising.
3. Update Cookies.cshtml so it reflects the Cookies used by your website as listed in step 2.    

### Build and Test
* Check the Cookie Information Page appears when you:
  * click the link in the Cookie Consent banner.
  * click the link in page footer.
* Confirm the Cookie Information Page contains the Cookies used by your website and they are correctly classified. 


