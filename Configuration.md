# Global configuration

Currently, global configuration options of Keycloak are set using system properties.
![http://test](test)
### Email
To configure SMTP settings for sending emails, use standard ![https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html](JavaMail properties) prefixed with `keycloak`. For example:
    keycloak.mail.smtp.from=auto@keycloak.org
    keycloak.mail.smtp.host=localhost
    keycloak.mail.smtp.port=25

### Social
* keycloak.social.facebook.key - Facebook App ID
* keycloak.social.facebook.secret - Facebook App Secret
* keycloak.social.google.key - Google Client ID
* keycloak.social.google.secret - Google Client Secret
* keycloak.social.twitter.key - Twitter Client Key
* keycloak.social.twitter.secret - Twitter Client Secret