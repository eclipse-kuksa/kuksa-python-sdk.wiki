Notes on ongoing migration

# General Strategy

No functional changes planned, but some design decisions

* We use kuksa.val as submodule to access old KUKSA Server JWT tokens
* We use kuksa-common as submodule to access example TLS credentials


# Tests/Examples

## Running TLS/JWT towards Databroker

Alt 1, using only local data

```
erik@debian4:~/migration/kuksa.val/kuksa-client$ kuksa-client --token_or_tokenfile /home/erik/kuksa-common/jwt/actuate-provide-all.token --cacertificate /home/erik/kuksa-common/tls/CA.pem --tls-server-name localhost grpcs://127.0.0.1:55555
```

Alt 2, relying on default TLS data (which works, as same as of server)

```
erik@debian4:~/migration/kuksa.val/kuksa-client$ kuksa-client --token_or_tokenfile /home/erik/kuksa-common/jwt/actuate-provide-all.token  --tls-server-name localhost grpcs://127.0.0.1:55555
```
