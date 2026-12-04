# NeoShoe firmware updates

This repository only holds **signed, encrypted firmware releases** for NeoShoe lights (ESP32-S3).
Lights check `releases/latest/download/manifest.json` and install a newer version from the
NeoShoe app (*Light settings → Firmware update*).

Every release has two files:
- `neoshoe-fw-<version>.bin`: the firmware, **encrypted** (AES-256). Without the key, which only
  the lights and the developer have, it can't be read or used.
- `manifest.json`: the version, size, encryption and an **ECDSA P-256 signature** over the
  encrypted file and its version.

A light only installs firmware whose signature matches the public key built into it, and only
versions newer than its own. If a new version doesn't start properly, it rolls back automatically.
So a file placed here, or swapped on the way, can't take over a light.
