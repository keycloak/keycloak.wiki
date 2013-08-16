User should be able to manage their accounts themselves. This should be implemented as part of the forms module (using jsf).

User should be able to manage:

* User profile - view and change user profile
* Password - change password (including setting password if none is set, for example if logged in with social)
* Manage TOTP - view and configure totp
* Social accounts - view linked accounts, link/unlink accounts
* Authorized application - view authorized applications (including scopes) and de-authorize apps

A user could potentially also be able to view roles, groups, applications, etc.

There can be a link to manage your account from the login page, but I guess there should also be a well known URL that users can go to (for example www.keycloak.com/account)