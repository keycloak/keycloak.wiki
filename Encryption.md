# Encryption technology used in Keycloak

### PBKDF2

* Hash passwords stored in the database - users can configure number of iterations

### SHA256 with RSA

* Uses private/public keys associated with Realm
* Sign access codes
* Sign access tokens and refresh tokens (JSON Web Signature (JWS)) 