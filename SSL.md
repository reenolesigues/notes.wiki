# SSL Certificates

## Encoding Extensions
### .der
* binary encoded
### .pem
* base64 encoded
## Certificate Extensions
### .cer (for linux)
* could be der(binary) encoded or pem(base64) encoded
* interchangeable with .crt if both are base64/PEM encoded
### .crt (for windows)
* could be der(binary) encoded or pem(base64) encoded
* interchangeable with .cer if both are base64/PEM encoded
### .key
* extension used for keys
* can be PEM/DER encoded

## View PEM encoded certificate
> openssl x509 -in cert.pem/.cer/.crt -text -noout <
if error, you are viewing a binary/DER encoded certificate
## View DER encoded Certificate
> openssl x509 -in certificate.der/.cer/.crt -inform der -text -noout <
if error, you are viewing a base64/PEM encoded certificate
## View key content
> openssl rsa -noout -text -in server.key <