# Global configuration

Currently, global configuration options of Keycloak are set using system properties.

### Email
To configure SMTP settings for sending emails, use standard [JavaMail properties](https://javamail.java.net/nonav/docs/api/com/sun/mail/smtp/package-summary.html) prefixed with `keycloak.`. 

For example:

    keycloak.mail.smtp.from=auto@keycloak.org
    keycloak.mail.smtp.host=localhost
    keycloak.mail.smtp.port=25

### Social
* `keycloak.social.facebook.key` - __Facebook App ID__
* `keycloak.social.facebook.secret` - __Facebook App Secret__
* `keycloak.social.google.key` - __Google Client ID__
* `keycloak.social.google.secret` - __Google Client Secret__
* `keycloak.social.twitter.key` - __Twitter Client Key__
* `keycloak.social.twitter.secret` - __Twitter Client Secret__