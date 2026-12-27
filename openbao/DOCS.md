# OpenBao

Runs the official OpenBao `bao` binary with integrated Raft storage in the add-on's persistent `/data`.

## First start

OpenBao starts **uninitialized and sealed**. From a machine with the `bao` CLI:

```sh
export BAO_ADDR=http://homeassistant.local:8200
bao operator init
bao operator unseal   # repeat with 3 of the 5 keys
```

Store the unseal keys and root token somewhere safe, **outside** Home Assistant. OpenBao must be unsealed again after every restart.

## Options

| Option | Description |
| --- | --- |
| `log_level` | trace, debug, info, warn, error |
| `ui` | Enable the web UI at `:8200/ui` |
| `tls_enabled` | Serve HTTPS using a certificate from Home Assistant's `/ssl` folder (e.g. from the Let's Encrypt or Duck DNS add-on) |
| `certfile` | Certificate file name inside `/ssl` (default `fullchain.pem`) |
| `keyfile` | Private key file name inside `/ssl` (default `privkey.pem`) |
| `api_addr` | Address clients use to reach OpenBao; defaults to the add-on hostname |

Note: port 8200 is exposed on the host; enable TLS or restrict access if your network is untrusted.


## Second listener on host port 8200
The server also listens on container port `8210` (same API, same TLS). It is not published by default. To serve OpenBao on host port 8200 as well as your existing port, open the add-on's **Network** settings and set `8210/tcp` to `8200`. Do this only after whatever else used host port 8200 is gone.
