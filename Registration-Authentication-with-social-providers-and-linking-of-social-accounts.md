**1. Registration flow** 
* User is not yet registered in Keycloak
* On login/registration screen there will be links to registered social providers (Facebook, Google, Twitter...) for given realm. User can use them to trigger social login
* After successful social login is user registered to Keycloak

**NOTE:** Some attributes will be prefilled from social provider, but not all. Should we redirect to registration screen at this point where can user fill password/credentials and missing attributes (For example email, which is not provided by Twitter) ? Maybe administrator could control this via configuration option (Check whether it's mandatory for users to have password/OTP or it's sufficient to have just social provider (In second case could be user logged just via social provider)). Related JIRA is https://issues.jboss.org/browse/KEYCLOAK-25

**2. Login flow**
* User is already registered in Keycloak as user "x" and his account is linked with social network "y"
* User authenticates via social network "y". He will be automatically logged into Keycloak as user "x"

**3. Linking social accounts for existing users**
* User is already registered and authenticated in Keycloak, but his keycloak account is not linked with social provider "x"
* In Keycloak UI, there will be possibility to link account with various social providers. So after successful social login will be Keycloak account linked with social provider account. Next time user will be able to login with this social provider (flow 2)
* In case that this social account is already linked with other Keycloak account, the error will be thrown and linking won't happen (For example: Keycloak user "john" wants to link Google account "mposolda@gmail.com", but this Google account "mposolda@gmail.com" is already linked with other Keycloak user "james"). We shouldn't allow to link same Social account with more Keycloak accounts.
* Thanks to this, user can have more linked social accounts (For example user "mposolda@gmail.com" will be linked with Google user "mposolda@gmail.com" and Twitter user "MarekPosolda"). He could also have more linked social accounts of same social provider (For example 2 Google accounts linked with same Keycloak user)

**4. Unlinking social accounts for existing users**
* User has possibility to unlink previously linked social accounts.
* In Keycloak UI, there will be possibility to unlink previously linked social account. When social provider is unlinked, user won't have possibility to login into Keycloak with it (unless it will be linked again)

**5. Linking social accounts for existing users during login**
* User is registered in Keycloak with the email "aaa@gmail.com", but he is not logged and he doesn't have linked social account
* User will login via social provider where he is registered via the email "aaa@gmail.com". 
* Keycloak should recognize that user with this email/username already exists, so it shouldn't try to register new user but instead link this user with existing Keycloak account "aaa@gmail.com"
* If user confirm that he wants to link account, he needs to authenticate again to Keycloak by some other way. So we should likely redirect to login form at this moment, so user needs to authenticate again 

**NOTE:** Flow 5 is similar to flow 3. Both flows are about linking social provider with existing KeyCloak account. Only difference is, that in case 5 is user not authenticated to KeyCloak before the flow startup. Flow 5 is a bit more complex because linking accounts without re-authentication to Keycloak could lead to security hole. Especially in case when social provider doesn't verify email addresses of it's users. AFAIK most of social providers are doing it, but we probably shouldn't rely on it and force users to re-authenticate (or maybe control the behaviour with the realm configuration option)
