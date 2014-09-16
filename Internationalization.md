Notes with regards to supporting internationalization of login forms and account management.

* OpenID Connect: `ui_locales` query param allows application to pass a space-separated list of [language tags](http://tools.ietf.org/html/rfc5646)

### Locale to use

Locale to use is first of the following that returns a result:

* Locale manually configured by user
* `ui_locales` query param
* `Accept-Language` header
* Default locale for realm

### Manually configure locale

If enabled in the realm users should be able to manually set the locale. This can be done either by selecting a drop-down on the login forms and account management. Or by editing the users profile.

Once a user has selected a locale we should store the choice in a locale cookie. This cookie should have the maximum age.

If the locale cookie is present that locale should always be used. If not available we need to wait until a user has logged-in. If the user profile has a locale associated with it we should set the locale cookie so the correct locale can be displayed on next login.

### What should be internationalized

Our built-in themes should only internationalize messages. We should strive to make templates, stylesheets and images work on all locales.

* Messages
* Templates
* Stylesheets
* Images

### What locales do we need to support

* English