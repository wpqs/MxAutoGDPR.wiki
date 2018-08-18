### Source Code:
* [Windows, IIS, SQL Server, ASP.NET Core 2.0 MVC](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20)


### Overview
There are three main elements to this solution:
* **ActionFilterAttribute** - middleware that handles all calls to the website, checks/sets the consent cookie and sets the viewBag values to control the display of the consent UI
* **SiteController** - a controller that handles the form actions from the Consent UI - sets the cookie and redirects to the page needed to handle the given url and query.
* **Consent UI** - a partial view with two buttons, a message with link to cookie page. Each button is in its own <Form> to ensure it will always work even with javascript disabled

### Integration with ASP.NET MVC website:
* To ensure the ActionFilterAttribute is invoked add before definition of each Controller class
* `[CookieConsent]`
* where CookieConsent is the class name of the ActionFilterAttribute without the 'Attribute' 
* To ensure the Consent UI appears on every page add to _Layout.cshtml below menu and before @RenderBody
* `@if (CookieConsent.AskCookieConsent(ViewContext))
* {
*    @Html.Partial("_CookieConsentMessage")
* }`
		
