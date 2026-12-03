# NeoShoe firmware updates

This repository only holds **signed firmware releases** for NeoShoe devices (ESP32-S3).
Lights check `releases/latest/download/manifest.json` and install a newer version from the
NeoShoe app (*Device settings → Firmware update*).

Every release has two files:
- `halycon-fw-<version>.bin`: the firmware.
- `manifest.json`: the version, size and an **ECDSA P-256 signature** over the firmware and its version.

A light only installs firmware whose signature matches the public key built into it, and only
versions newer than its own. If a new version doesn't start properly, it rolls back automatically.
So a file placed here, or swapped on the way, can't take over a device.
