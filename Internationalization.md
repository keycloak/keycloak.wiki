Notes with regards to supporting internationalization of login forms and account management.

* OpenID Connect: `ui_locales` query param allows application to pass a space-separated list of [language tags](http://tools.ietf.org/html/rfc5646)

### Locale to use

Locale to use is first of the following that returns a result:

* `ui_locales` query param
* `Accept-Language` header
* Options set by user
* Default locale for realm

#### Options to override locale

We could provide an option to change the locale on login forms and account management. This could be enabled on a realm basis. We can store the selected locale in a cookie as well as associated with a user.

Users could also be allowed to select their preferred locale when registering. This information is then useful to pass on to the application itself.

If the locale cookie is present its locale is used. Otherwise we'll have to wait for a user to login before selecting the locale. Once a user is logged in we should reset the locale cookie.

### What should be internationalized

* Messages
* Templates
* Stylesheets
* Images