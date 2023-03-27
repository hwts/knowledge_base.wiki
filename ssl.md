## Создание самоподписанного сертификата

```bash
#!/bin/bash

DNS=example.domain.com
CERT_DIR=/etc/ssl/certs
DST_CERT_DIR=/etc/example/ssl
VALID_DAYS=3650

openssl req -x509 -nodes -newkey rsa:4096 -keyout $CERT_DIR/$DNS.key -out $CERT_DIR/$DNS.crt -days $VALID_DAYS -subj "/CN=$DNS" -extensions SAN -config <(cat /etc/ssl/openssl.cnf <(printf "[SAN]\nsubjectAltName=DNS:$DNS")) -sha256

cp $CERT_DIR/$DNS.crt $DST_CERT_DIR/
cp $CERT_DIR/$DNS.key $DST_CERT_DIR/

chmod 600 $DST_CERT_DIR/$DNS.crt $DST_CERT_DIR/$DNS.key
```