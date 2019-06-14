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
> openssl x509 -in cert.pem/.cer/.crt -text -noout

if error, you are viewing a binary/DER encoded certificate
## View DER encoded Certificate
> openssl x509 -in certificate.der/.cer/.crt -inform der -text -noout

if error, you are viewing a base64/PEM encoded certificate
## View key content
> openssl rsa -noout -text -in server.key

## Checking if key matches certificate
> openssl x509 -noout -modulus -in server.cer | openssl md5

must match
> openssl rsa -noout -modulus -in server.key | openssl md5

One liner comparison:
> openssl x509 -noout -modulus -in server.cer | openssl md5 ; openssl rsa -noout -modulus -in server.key | openssl md5

If I want to check to which key or certificate a particular CSR belongs you can compute
> openssl req -noout -modulus -in server.csr | openssl md5

## PEM to DER
> openssl x509 -in cert.crt -outform der -out cert.der

## DER to PEM
> openssl x509 -in cert.crt -inform der -outform pem -out cert.pem

## Combination
In some cases it is advantageous to combine multiple pieces of the X.509 infrastructure into a single file.  One common example would be to combine both the private key and public key into the same certificate.
The easiest way to combine certs keys and chains is to convert each to a PEM encoded certificate then simple copy the contents of each file into a new file.   This is suitable for combining files to use in applications lie Apache.

## COMBINE CERTIFICATE CHAIN:
Be sure to follow/match server certificate extension
> cat CACertificate-INTERMEDIATE-1.cer ServerCertificate.cer > all.cer

## Generating Keystore from certificate chain and key
> openssl pkcs12 -export -in all.cer -inkey services.key -out keystore.p12

## Checking Certificate Chain:
> openssl s_client -showcerts -connect url.com:443 <-tls1_2>


## Importing certificate to cacerts via Keytool
> keytool -importcert -file certificate.cer -keystore keystore.jks -alias "Alias" 
