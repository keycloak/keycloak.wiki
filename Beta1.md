Must Have:

* Fine grain import/export of keycloak store (https://issues.jboss.org/browse/KEYCLOAK-309)
* LDAP/AD support (https://issues.jboss.org/browse/KEYCLOAK-316)
* ~~Audit Log (https://issues.jboss.org/browse/KEYCLOAK-324)~~
* Acct Service oauth revocation (https://issues.jboss.org/browse/KEYCLOAK-312)
* Social login remember me (https://issues.jboss.org/browse/KEYCLOAK-332)
* Brute force attack protection (https://issues.jboss.org/browse/KEYCLOAK-81)
* Email notifications on audit events (https://issues.jboss.org/browse/KEYCLOAK-253)
* Mobile adapters (~~https://issues.jboss.org/browse/KEYCLOAK-308~~, https://issues.jboss.org/browse/KEYCLOAK-307, https://issues.jboss.org/browse/KEYCLOAK-306)
* ~~Admin console needs to be rebrandable and support different themes. 
This is an Aerogear requirement (https://issues.jboss.org/browse/KEYCLOAK-384)~~
* Server needs to be able to run on Resteasy 2.3.6 (EAP 6.x).  A must if 
we want to get keycloak into EAP through UPS.
* Multi-tenant adapter abilities (for Travis)
* Any bootstrap requirements Aerogear needs

Would like to have:
* Jira adapter.  Have a good idea on how to implement, just need to find 
the time or a volunteer.
* Tomcat, Jetty adapters
* Access control by IP Address and user geo location.  i.e. block users 
from logging in from China, or warn them.  Google does a warning if 
somebody logged into your account from China. Its how I found out how 
somebody hacked my account a few years ago.  i have a pretty good idea 
on how to implement this, just need to find the time or a volunteer.
* Invalidate cookies for a specific device/browser through acct mngmt - for example if someone used remember me option on a public machine by mistake they need to be able to view devices/browsers with access, and invalidate specific machines
* Multi-factory authentication SPI, and implement add one more multi-factor auth type - to show that we're not hard-coded to Google 
* Installed application adapter - extract code from example into an adapter
* Rest endpoints for realm user management - non-admin access to users in a realm. Some applications may want to be able to lookup users. Something like 'realm/<myrealm>/users'? Same as for account we'd have a few roles for a 'user-management' application that can be granted to users
* Secured storage of private keys