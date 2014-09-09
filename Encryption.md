# Encryption technology used in Keycloak

### PBKDF2

* Hash passwords in database - number of iterations is configurable through admin console

### SHA256 with RSA

* Uses private/public keys associated with Realm
* Sign access codes
* Sign access tokens and refresh tokens (JSON Web Signature (JWS)) 