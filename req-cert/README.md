# req-cert.py

Script to demonstrate how to request via CZERTAINLY API.

```
./req-cert.py -h
usage: req-cert.py [-h] --URL URL --CA CA --RA_profile RA_PROFILE --csr CSR --out OUT [--insecure] [--verbose] [--cert CERT] [--key KEY]
                   [--client-id CLIENT_ID] [--client-secret CLIENT_SECRET] [--keycloak-url KEYCLOAK_URL] [--realm REALM]

req-cert.py: an example how to use API to request certificate through CZERTAINLY

options:
  -h, --help            show this help message and exit
  --URL URL             URL where CZERTAINLY is running (default: https://czertainly.local)
  --CA CA               Name of CA registered in CZERTAINLY instance
  --RA_profile RA_PROFILE
                        RA profile of CA registered in CZERTAINLY instance
  --csr CSR             PEM file Certificate Signing Request
  --out OUT             Where to store the certificate
  --insecure            disable certificate validation (default: False)
  --verbose             be verbose (default: False)

authentication (choose certificate or OAuth):
  --cert CERT           PEM file with admin certificate for CZERTAINLY instance
  --key KEY             PEM file with key for admin certificate for CZERTAINLY instance
  --client-id CLIENT_ID
                        OAuth2 client ID
  --client-secret CLIENT_SECRET
                        OAuth2 client secret (default: environment variable CZERTAINLY_CLIENT_SECRET)
  --keycloak-url KEYCLOAK_URL
                        Keycloak base URL, e.g. https://czertainly.local/kc
  --realm REALM         Keycloak realm (default: CZERTAINLY)
```

Create CSR:
```
openssl req -new -nodes -keyout key.pem -out csr.pem -config openssl.conf
```

## Authentication

Either a client certificate (`--cert` + `--key`) or OAuth2 client credentials
(`--client-id` + `--client-secret` + `--keycloak-url`, optionally `--realm`) must be given,
never both: when a client certificate is sent, the platform ignores the token.

```
export CZERTAINLY_CLIENT_SECRET=...
./req-cert.py --URL https://czertainly.local --keycloak-url https://czertainly.local/kc --realm ILM --client-id req-cert --CA ejbca.3key.company --RA_profile ejbca-tls --csr csr.pem --out out/cert.pem
```

The client secret can be passed by `--client-secret` or, to keep it out of the process list,
by the environment variable `CZERTAINLY_CLIENT_SECRET`.

What has to exist for OAuth2 to work:

* Keycloak client in the realm used by the platform: confidential (client authentication on),
  service accounts enabled, other flows disabled.
* Mappers on that client, same as on the client used by the platform itself (`ilm`):
  audience mapper adding the platform client (`ilm`) to `aud`, user property `username` to
  claim `username`, user attribute `groups` to claim `roles`.
* User in CZERTAINLY named `service-account-<client-id>` with a role allowing to list
  authorities and RA profiles and to issue and download certificates. Users are not created
  automatically unless the platform is configured to do so.

Performance testing:
```
time seq 100 200 | parallel -j 10 python3 req-cert.py --URL https://demo.czertainly.online --cert ~/3K/client1.pem --key ~/3K/client1.key --CA ejbca.3key.company  --RA_profile ejbca-tls --csr csr.pem  --out "out/cert_{}.pem"

real  2m44.266s
user  0m28.506s
sys   0m3.009s
```
Above tries to issue 10 certificates in parallel. Totaly 100 certificates were issued in 164seconds.
