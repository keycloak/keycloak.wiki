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
* Examples
    * Demo (local and remote)
        * <a href="http://localhost:8080/customer-portal/">Customer Portal</a>
        * Customer Admin ([http://localhost:8080/customer-portal/admin/admin.jsp])
        * Customer Portal JS ([http://localhost:8080/customer-portal-js/])
        * Customer Portal CLI    
        * Admin Access ([http://localhost:8080/admin-access/admin/admin.jsp])
        * Product ([http://localhost:8080/product-portal/])
        * Angular Product ([http://localhost:8080/angular-product/])
        * Third Party ([http://localhost:8080/oauth-client/])
        * Third Party CDI ([http://localhost:8080/oauth-client-cdi/])
    * JS Console (local and remote)
    * Theme
    * Providers
        * Audit Listener Sysout
        * Audit Provider Mem
        * Auth Properties