Getting started guide will exist for users that just want to test drive Keycloak.

. Purpose of this Guide
. System Requirements
.. Java 8
.. Keycloak Server
.. Wildfly or EAP 7
.. Quickstart OIDC App
. Install the auth server
.. Unzip
.. Change ports so we can run keycloak and app server on same machine
.. Boot server
.. Create initial master realm and admin user
. Create a demo realm
. Create a User
.. Set initial password
. Create an OIDC Client
.. Download keycloak.json file
. Install the App Server
.. Unzip
.. Install the client adapter
.. Boot
. Build the OIDC Quickstart
.. Copy the keycloak.json file
.. mvn clean install wildfly:deploy
. Visit the application
