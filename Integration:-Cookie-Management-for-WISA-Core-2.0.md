### Specifications:

* [Cookie Management](https://github.com/wpqs/MxAutoGDPR/wiki/Specification:-Cookie-Management)

_Note: This implementation only allows for the deletion of the Consent Cookie. It doesn't list all the Cookies sent to your website by the user's browser and allow for the removal of non-essential ones._

### Source Code:

* [Windows, IIS, SQL Server, ASP.NET Core 2.0 MVC](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20)


### Integration with ASP.NET MVC website:
1. Copy the following files from the [sample WebApp](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20/GDPRCore20WebApp) into the same folders in your project
* **Controllers\HomeController.cs** - just needed for implementation of RevokeConsentCookie() which is the handler for the form in Cookies.cshtml
* **Views\Home\Cookies.cshtml** - provides form for deleting Consent Cookie
* **Filters\CookieConsentAttribute.cs**  - just needed for Consent Cookie name 
* **Services\CookieConsent.cs** - provides methods to set and delete cookies
 

### Build and Test
* Open the Cookie Information Page and scroll to the Management section:
  * Check that MxConsentCookie appears
  * Click the Remove button - returns to Home page
  * Click the home page item in the menu bar to refresh the page
  * Check that the 'Cookie' Consent Banner appears
