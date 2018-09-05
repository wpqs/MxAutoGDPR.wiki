### Acknowledgement
* [Derived from work of Maarten Sikkema, Macaw Nederland BV](https://www.macaw.nl/inspiratie/blogs/implementing-european-cookie-law-compliance-in-asp-net-mvc)

### Specifications:

* [Cookie Consent](https://github.com/wpqs/GDPR-Samples/wiki/Specification:-Cookie-Consent)

### Source Code:

* [Windows, IIS, SQL Server, ASP.NET Core 2.0 MVC](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20)

### Overview
There are three main elements to this solution:
* **ActionFilterAttribute** - middleware that intercepts calls to the website, checks/sets the consent cookie and sets the ViewBag values to control the display of the consent UI
* **SiteController** - a controller that handles the form actions from the Consent UI - sets the cookie and redirects to the page needed to handle the given url and query.
* **Consent UI** - a partial view with two buttons, a message with link to cookie page. Each button is in its own Form to ensure it will always work even with javascript disabled

### Integration with ASP.NET MVC website:
1. Copy the following files from the [sample WebApp](https://github.com/wpqs/GDPR-Samples/tree/master/Src/WISA/GDPR-AspNetCore20/GDPRCore20WebApp) into the same folders in your project
* Filters\CookieConsentAttribute.cs
* Services\CookieConsent.cs
* Controllers\SiteController.cs
* Views\Shared\_CookieConsentMessage.cshtml
* Views\Home\Cookies.cshtml
   
2. To ensure the ActionFilterAttribute is invoked add before definition of each Controller class

```
[CookieConsent]
```
3. Edit Views\Shared\_Layout.cshtml and add the following below the menu items and before `@RenderBody` to ensure the Consent UI appears when AskCookieConsent is set
 
```
@if (CookieConsent.AskCookieConsent(ViewContext))
{
    @Html.Partial("_CookieConsentMessage")
}
```

4. Edit Controllers\HomeController.cs to display the Cookies view and handle the revoking of CookieConsent 

```
public IActionResult Cookies()
{
   return View();
}
	
[HttpPost]
public ActionResult RevokeConsentCookie()
{
   CookieConsent.RemoveConsentCookie(Response, this);
   ViewBag.AskCookieConsent = false;
   ViewBag.HasCookieConsent = false;
   ViewBag.CookieConsentFound = false;
	
   return View("Index");
}
```		
### Build and Test
* Check the Cookie message appears when you first land on the index page, but disappears when you 'Allow', 'Decline' or move to another page (implicit consent). The Cookie messsage should not then appear either when you move to a further page or land on the index page again, say the following day.

* Revoke the ConsentCookie by going to the Cookies page and pressing Revoke. You will then be returned to the Index page, but moving to another page (or landing on the index page in the future) will result in the Cookie message appearing.

* Revoke the ConsentCookie and then check that the Cookie message appears when you attempt to land on the Test page using the url https://localhost:44303/Home/Test?id=5. Clicking 'Allow' (or Decline) should result in the Test page being redisplayed without the Cookie message, as you would expect
