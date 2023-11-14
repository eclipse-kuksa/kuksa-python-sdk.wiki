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

## Running TLS/JWT against KUKSA Server

Default should work
```
erik@debian4:~/migration/kuksa.val/kuksa-client$ kuksa-client wss://127.0.0.1:8090

     ⢀⣤⣶⣾⣿⢸⣿⣿⣷⣶⣤⡀
    ⣴⣿⡿⠋⣿⣿   ⠈⠙⢿⣿⣦
   ⣾⣿⠋  ⣿⣿  ⣶⣿  ⠙⣿⣷
  ⣸⣿⠇   ⣿⣿⠠⣾⡿⠃   ⠸⣿⣇  ⣶ ⣠⡶⠂ ⣶  ⢰⡆ ⢰⡆⢀⣴⠖ ⢠⡶⠶⠶⡦   ⣰⣶⡀
  ⣿⣿    ⠿⢿⣷⣦⡀     ⣿⣿  ⣿⢾⣏   ⣿  ⢸⡇ ⢸⡷⣿⡁  ⠘⠷⠶⠶⣦  ⢠⡟⠘⣷
  ⢹⣿⡆   ⣿⣶⠈⢻⣿⡆   ⢰⣿⡏  ⠿ ⠙⠷⠄ ⠙⠷⠶⠟⠁ ⠸⠇⠈⠻⠦ ⠐⠷⠶⠶⠟ ⠠⠿⠁ ⠹⠧
   ⢿⣿⣄  ⣿⣿  ⠿⣿  ⣠⣿⡿
    ⠻⣿⣷⡄⣿⣿   ⢀⣠⣾⣿⠟    kuksa-client CLI
     ⠈⠛⠇⢿⣿⣿⣿⣿⡿⠿⠛⠁     0.4.1a1.post2+git.76055ce6.dirty

Default tokens directory: /home/erik/migration/kuksa.val/submodules/kuksa.val/kuksa_certificates/jwt

Connecting to VSS server at 127.0.0.1 port 8090 using VISS protocol.
TLS will be used.
connect to wss://127.0.0.1:8090
Websocket connected. Negotiated subprotocol None

Test Client> authorize /home/erik/migration/kuksa.val/submodules/kuksa.val/kuksa_certificates/jwt/
all-read-write.json.token    single-read.json.token       super-admin.json.token       
Test Client> authorize /home/erik/migration/kuksa.val/submodules/kuksa.val/kuksa_certificates/jwt/all-read-write.json.token 
{
  "TTL": 1767225599,
  "action": "authorize",
  "requestId": "7f52f9d9-0004-4a0a-9e22-5ba8e1112726",
  "ts": "2023-11-14T08:05:03.1699949103Z"
}

Test Client> setValue Vehicle.Speed 43
{
  "action": "set",
  "requestId": "9b9d3c56-9686-4ef6-acc6-5d803ce257dc",
  "ts": "2023-11-14T08:05:05.1699949105Z"
}
```