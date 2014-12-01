### Admin services
Those should be quite done once proposed changes will be merged to hawtio.

- Web console (hawtio) -- Keycloak integration done and shared with hawtio team https://github.com/hawtio/hawtio/issues/1779 
- SSH -- Done with DirectAccessGrantsLoginModule, so people are able to login to Fuse via SSH with username/password from keycloak
- JMX access through RMI -- Done with DirectAccessGrantsLoginModule similarly like SSH

Instructions for hawtio, SSH and JMX are on https://github.com/mposolda/hawtio/blob/hawtio-keycloak/sample-keycloak-integration/README.md (Not sure if hawtio codebase is best place to share them, maybe location will be changed later)

## Applications
Mostly TODO

- CXF, Camel -- Those should be secured by Keycloak Jetty adapter. For now there is JaxrsFilter for secure JAXRS Filter, which was tested with Apache CXF JaxRS application. 
- ActiveMQ -- Not sure atm, should be secured with Jetty adapters or DirectAccessGrantsLoginModule 
- Fabric8 - TODO
