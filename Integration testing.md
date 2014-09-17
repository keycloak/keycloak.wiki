# Overview

It should be possible to run the same testsuite with a different combination of:

* Server environment (Keycloak deployed to WF, EAP, AS7, Docker, OpenShift)
* Client (for adapter testing)
* Browser (Chrome, Firefox, Internet Explorer)
* OS (Linux, Windows)
* DB (Oracle, MySQL, MongoDB, etc..)

Further it should be possible to automate the staging of the test environment or manually create an environment.

# Categories

* Server
    * Account management
    * Login forms
    * Admin console
    * Admin endpoints
    * Social
    * LDAP / federation
* Adapters
* Demo

# Adapter testing

We should provide a adapter testsuite that can run against:

* Embedded server and client
* External server and client

If we're testing the WildFly adapter, JavaScript adapter or Tomcat adapter we should run the same testsuite. This means that we need a test client implemented for all adapters that behaves in the same way.

To automate running the testsuite with different environments we could use Docker. We'd have one Docker image to start a Keycloak Server and for each target adapter environment we'd have Docker images with the required server and test client.

### What to test

Not everything is applicable to all adapters, so we need to have a mechanism to configure the testsuite for each adapter. For example the JavaScript adapter doesn't support bearer-only or confidential clients.

* Single-sign on
* Single-sign out
* Bearer-only (REST services)
* Confidential clients
* Retrieve public keys from server
* Sign-in error
* Refresh token
* Expired refresh token
* Expired session
* Remember me
* SSL Required
* CORS
* Use resource roles
* Use realm roles
* Admin URL
    * Push logout
    * Push not-before
    * Get session stats
    * Get user stats
    * Get version   
