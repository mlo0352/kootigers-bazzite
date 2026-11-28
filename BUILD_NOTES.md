# Build notes

- Completed: `2026-08-14T18:37:57-04:00` (America/New_York)
- Universal Blue image-template commit: `3430fb692292cc1aec6c134913816bfc42094c81`
- PiercingXX/arch-mini-mod commit: `12062ee4b5f0691eeafde64f056380ed94e97098`
- Final successful build/configuration commit: `39bc59aeffa70476638f79b9c8cbe2458ca7f119`
- Successful OCI workflow run ID: `31844477182`
- Successful ISO workflow run ID: `31845898153`
- GHCR image: `ghcr.io/mlo0352/kootigers-bazzite:latest`
- Verified GHCR manifest digest: `sha256:7621032f1f2abc11a54ed232dc5415ec5506e90e5a969e5390dc87e4fa477ba5`
- Final ISO: `kootigers-bazzite-amd64.iso`
- ISO size: `5966096384` bytes (`5.556360` GiB)
- ISO SHA-256: `6d5fcb5c10a7946d0e9b78f6ba15d0f043a5637fcb5abd609ed3465abc487762`

## Maintenance update: 2026-11-28

- Scheduled builds began failing after GHCR garbage-collected the old untagged
  Bazzite manifest pinned by the original Containerfile.
- Repair commit: `7fe1f0aae370840082b8756c70d1860549a0078d`
- Successful repair OCI workflow run ID: `46176997372`
- Verified repaired GHCR manifest digest:
  `sha256:9c9fb93c1187c80bf538a7d3c3bda1306d5509b1aabac914e8345fd4ee128794`
- The Containerfile now follows the current Universal Blue template by tracking
  `ghcr.io/ublue-os/bazzite:stable` without a digest that can become unreachable.

## Important deviations from the upstream template

- The project uses the template's normal Bazzite KDE stable base and removes the
  example `tmux` package and `podman.socket` enablement. As of the maintenance
  update above, it follows the current template's unpinned `stable` reference.
- The ISO-only workflow directly selects `disk_config/iso-kde.toml`, resolving
  the upstream workflow's stale `disk_config/iso.toml` reference. It builds
  only an amd64 Anaconda ISO and uploads it to GitHub Actions; ARM, QCOW2, and
  S3 output are not configured.
- Current bootc-image-builder requires an explicit root filesystem for this
  Bazzite image, so the workflow passes `rootfs: btrfs`.
- Bazzite's Terra repository files refer to GPG keys through container-local
  `file://` paths. Those URLs are rewritten in the target image to the matching
  official `https://repos.fyralabs.com/<repo>/key.asc` endpoints so the
  external ISO dependency solver can retain GPG verification.
- `iio-sensor-proxy` was already present in the current Bazzite base. The build
  verifies it and retains a Fedora-repository fallback, but does not enable its
  D-Bus-activated service manually.

## Installer and physical-hardware status

The successful legacy Anaconda ISO is built from installer RPMs and embeds the
custom Bazzite OCI payload. The target image's immutable `/usr` files are not
the Anaconda live runtime, so the custom touchscreen service does not run
during installation. Touch nevertheless worked in the graphical installer on
the tested unit using the installer runtime's native hardware support. This is
an observed result rather than a guarantee for future installer builds; a USB
mouse or keyboard should still be available.

CI verified the touchscreen files, enabled service, sensor package, and current
Bazzite kernel modules. The final ISO was independently hashed on Windows and
its ISO9660 contents were listed successfully, including BIOS/UEFI boot files,
kernel/initrd, `images/install.img`, and the embedded OCI layout.

On November 28, 2026, the image was installed on the physical KooTigers unit.
Touch worked in the graphical installer and immediately in the installed
system, with correct input mapping on the built-in LCD. Wi-Fi, audio, and
automatic screen rotation also worked. The following remain unverified:

- Bluetooth functionality on the tested unit.
- Touchscreen behavior across future device firmware changes.
