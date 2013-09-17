# Global configuration

Currently, global configuration options of Keycloak are set using system properties.

### Email
To configure SMTP settings for sending emails, use standard [JavaMail properties](https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html) prefixed with `keycloak.`. 

For example:

    keycloak.mail.smtp.from=auto@keycloak.org
    keycloak.mail.smtp.host=localhost
    keycloak.mail.smtp.port=25

### Social
* `keycloak.social.facebook.key` - _Facebook App ID_
* `keycloak.social.facebook.secret` - _Facebook App Secret_
* `keycloak.social.google.key` - _Google Client ID_
* `keycloak.social.google.secret` - _Google Client Secret_
* `keycloak.social.twitter.key` - _Twitter Client Key_
* `keycloak.social.twitter.secret` - _Twitter Client Secret_