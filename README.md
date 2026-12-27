# Home Assistant OpenBao Add-on

[![Add repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmikenabhan%2Fhomeassistant-openbao)

Add this repository in **Settings → Add-ons → Add-on Store → ⋮ → Repositories**, then install *OpenBao*.

Dependencies are first-party only: the official `openbao/openbao` image (binary) and Home Assistant's official add-on base image (bashio/s6).

## Versioning

The add-on version in `openbao/config.yaml` is the bundled OpenBao version (e.g. `2.7.4`). Renovate bumps it together with the `openbao/openbao` image in `openbao/Dockerfile`.

To ship an add-on change without an OpenBao release, append a revision suffix: `2.7.4-1`, then `2.7.4-2`, and so on. When Renovate moves to a new OpenBao version it resets the version to plain `2.8.0`, dropping the revision.
