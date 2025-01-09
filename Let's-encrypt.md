
+ CSR (demande)
+ CER/CRT/PEM (certificat)
  + CER/CRT (certificat chainés)
  + PEM (certificat chainés dans un même fichier)
+ DER (certificat binaire)

.crt
.pem
.cer
Dans /usr/local/share/ca-certificates



CSR = ... Request
+ Envoyée au CA

Le CA retourne un public certificate (public key)
Dans /etc/ssl/certs = .pem, .der, .crt, .cer
Dans /etc/ssl/private = .key (private key)



# Sources
+ https://letsencrypt.org/
