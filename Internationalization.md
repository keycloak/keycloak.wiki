Notes with regards to supporting internationalization of login forms and account management.

* OpenID Connect: `ui_locales` query param allows application to pass a space-separated list of [language tags](http://tools.ietf.org/html/rfc5646)

### Locale to use

Locale to use is first of the following that returns a result:

* Manually configured by user
* `ui_locales` query param
* `Accept-Language` header
* Default locale for realm

### Realm config

It should be possible to enable internationalization for a realm, as well as configure a list of supported locales.

We could also have a separate option to enable/disable drop-down to select locale.

### Manually configure locale

If realm has internationalization enabled users should be able to manually set the locale in a drop-down through the login forms and account management. Users should also be able to set a locale for their account when registering and also through the edit profile.

Once a user has selected a locale we should store the choice in a locale cookie. This cookie should have the maximum age.

If the locale cookie is present that locale should always be used. If not available we need to wait until a user has logged-in. If the user profile has a locale associated with it we should set the locale cookie so the correct locale can be displayed on next login.

### What should be internationalized

Our built-in themes should only internationalize messages. We should strive to make templates, stylesheets and images work on locales we support so we don't need to maintain multiple of these.

* Messages
* Templates
* Stylesheets
* Images

### What locales do we need to support

* English