Notes with regards to supporting internationalization of login forms and account management.

* OpenID Connect: `ui_locales` query param allows application to pass a space-separated list of [language tags](http://tools.ietf.org/html/rfc5646)

### Locale to use

Locale to use is first of the following that returns a result:

* `ui_locales` query param
* `Accept-Language` header
* Default locale for realm