```
openssl req -nodes -new -x509 -keyout server.key -out server.cert
openssl pkcs12 -export -in server.cert -inkey server.key -out server.pfx
```