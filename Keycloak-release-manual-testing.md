Test on:

* AS 7.1.1.Final
* EAP 6.2
* EAP 6.3.beta
* WildFly 8.1.0.Final

CI:
http://localhost:8080/customer-portal/
* Make sure all builds pass (except those which are disabled like DB2, OracleDS and MSAD) - https://jenkins.mw.lab.eng.bos.redhat.com/hudson/view/Keycloak/

Test:

* Admin console
* Social Login
    * Google
    * Twitter
    * Facebook
    * GitHub
* Examples
    * Demo (local and remote)
        * <a href="http://localhost:8080/customer-portal/">Customer Portal</a>
        * <a href="http://localhost:8080/customer-portal/admin/admin.jsp">Customer Admin</a>
        * <a href="http://localhost:8080/customer-portal-js/">Customer Portal JS</a>
        * Customer Portal CLI    
        * <a href="http://localhost:8080/admin-access/admin/admin.jsp">Admin Access</a>
        * <a href="http://localhost:8080/product-portal/">Product</a>
        * <a href="http://localhost:8080/angular-product/">Angular Product</a>
        * <a href="http://localhost:8080/oauth-client/">Third Party</a>
        * <a href="http://localhost:8080/oauth-client-cdi/">Third Party CDI</a>
    * JS Console (local and remote)
    * Basic Auth
    * Cordova
    * Fuse
    * SAML
    * Multi Tenant
    * Admin Client
    * Theme
    * Providers
        * Audit Listener Sysout
        * Audit Provider Mem
        * Auth Properties
* Upgrade from previous version (db upgrade)