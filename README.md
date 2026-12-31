<h1 align="center">
  <img align="top" width="44" src="https://raw.githubusercontent.com/TerminusDeus/portmaster-linux-release/refs/heads/main/assets/logo44.png">
  <span>Portmaster AnyLinux AppImage</span>
</h1>


<p align="center">
  <a href="https://github.com/TerminusDeus/portmaster-linux-release/releases/latest" target="_blank"><img alt="release" src="https://img.shields.io/github/v/release/TerminusDeus/portmaster-linux-release?label=release&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://github.com/TerminusDeus/portmaster-linux-release/actions/workflows/release.yml" target="_blank"><img alt="build" src="https://img.shields.io/github/actions/workflow/status/TerminusDeus/portmaster-linux-release/release.yml?branch=main&labelColor=%231e1e2e&color=%2300D4AA"></a>
  <span> </span>
  <a href="https://pkgforge-dev.github.io/Anylinux-AppImages/" target="_blank"><img alt="AnyLinux" src="https://img.shields.io/badge/AnyLinux-compatible-green?logo=linux&logoColor=white"></a>
</p>

## Overview

GitHub Action to fetch the latest **Portmaster** release from [`safing/portmaster`](https://github.com/safing/portmaster), download the official Linux `x86_64` `.deb` from [`updates.safing.io`](https://updates.safing.io), and package it as an **AnyLinux AppImage** with [`quick-sharun`](https://github.com/pkgforge-dev/Anylinux-AppImages) and `uruntime`.

## Why?

Portmaster on Linux:
- ❌ Ships as a `.deb` (or `.rpm`) instead of a portable AppImage
- ❌ Does not provide a fixed, predictable AppImage download URL
- ✅ Publishes signed releases and prebuilt `x86_64` packages on `updates.safing.io`
- ✅ Has a downloadable AUR `portmaster-bin` package that can bootstrap the binaries via `updatemgr`

This action solves that by:
- Detecting the latest version from `api.github.com/repos/safing/portmaster/releases/latest`
- Checking `gh release view "v<VERSION>"` and `gh release view "<VERSION>"` first so an existing release is never downloaded or rebuilt
- Downloading the primary `updates.safing.io` `.deb` (`Portmaster_<VERSION>_amd64.deb`) and extracting its internal layout with `dpkg-deb -c` to confirm both `portmaster` (UI) and `portmaster-core` (service daemon) are present
- Falling back to an AUR `portmaster-bin` bootstrap with `updatemgr` if the `.deb` endpoint is unavailable
- Bundling WebKitGTK, GTK3, the Tauri/WebKitGTK UI (`portmaster`), and the core service (`portmaster-core`) with `quick-sharun` (`DEPLOY_OPENGL=1`, `DEPLOY_WEBKIT2GTK=1`)
- Bundling the UI archives (`portmaster.zip`, `assets.zip`), initial intel data, the upstream `portmaster.service` unit, and an AppRun hook/helper so the first UI launch can install and enable the system service automatically
- Generating SHA256 checksums and publishing the AppImage and checksum in a GitHub release

## Available Downloads

Each release includes:
- **x86_64 AnyLinux AppImage**: `Portmaster-<VERSION>-x86_64.AppImage`
- **AppImage SHA256 checksum**: `Portmaster-<VERSION>-x86_64.AppImage.sha256`

> Only Linux `x86_64` is supported. ARM64 and 32-bit builds are not published.

Verify a download with:

```bash
sha256sum -c Portmaster-<VERSION>-x86_64.AppImage.sha256
```

## Install and Update

### Install with `bin`

Install the latest Portmaster AppImage using [`bin`](https://github.com/marcosnils/bin):

```bash
# Install bin
curl -fsSL https://marcosnils.github.io/bin/install.sh | sh

# Install Portmaster
bin install -a https://github.com/TerminusDeus/portmaster-linux-release

# Update Portmaster
bin update portmaster.appimage
```

### Install and auto-update with Gear Lever

Add the AppImage in [Gear Lever](https://github.com/mijorus/gearlever) and configure the wildcard update URL:

```text
https://github.com/TerminusDeus/portmaster-linux-release/releases/download/*/Portmaster-*-x86_64.AppImage
```

Gear Lever resolves the wildcard against the latest GitHub release and offers updates automatically.

### Manual install

Download the latest AppImage from the [releases page](https://github.com/TerminusDeus/portmaster-linux-release/releases/latest), verify its checksum, make it executable, and run it:

```bash
chmod +x Portmaster-<VERSION>-x86_64.AppImage
./Portmaster-<VERSION>-x86_64.AppImage
```

## Portmaster Core Service Notes

- The AppImage launches the **UI** (`portmaster`) in your user session. The privileged firewall component is `portmaster-core`, which is also bundled inside the AppImage.
- `portmaster-core` requires **root** or `CAP_NET_ADMIN` (plus related network capabilities such as `CAP_NET_RAW`, `CAP_NET_BIND_SERVICE`, and `CAP_SYS_PTRACE`/`CAP_BPF`/`CAP_PERFMON` for full functionality) and kernel support for nfqueue, eBPF, and iptables to enforce firewall rules.
- On the first UI launch, the AppImage installs and enables `portmaster.service` (using `pkexec`, `lxqt-sudo`, or `run0` for authorization) and then launches the UI. The service runs `portmaster-core` with the capabilities from the upstream systemd unit.
- The AppImage-managed installation owns:
  - `/usr/lib/portmaster/portmaster-core`, `/usr/lib/portmaster/portmaster.zip`, and `/usr/lib/portmaster/assets.zip`
  - `/usr/lib/systemd/system/portmaster.service`
  - `/var/lib/portmaster/intel/` initial intel files (seeded only when missing; later core updates are preserved)

  User configuration and runtime data in `/var/lib/portmaster` are not overwritten or removed.
- If an existing Portmaster service from a `.deb`/`.rpm`/AUR package (or a custom `/etc/systemd/system/portmaster.service`) is present, the AppImage leaves it untouched and uses it instead of installing a second managed copy. Remove the distribution package first if you want the AppImage to manage the service.
- When the AppImage version changes, the next launch prompts for authorization again and synchronizes the bundled core and UI archives with the service. A newer core already updated by Portmaster itself is not downgraded by an older AppImage.
- Service management is also available explicitly:

  ```bash
  ./Portmaster-<VERSION>-x86_64.AppImage --install-service
  ./Portmaster-<VERSION>-x86_64.AppImage --service-status
  ./Portmaster-<VERSION>-x86_64.AppImage --uninstall-service
  ./Portmaster-<VERSION>-x86_64.AppImage --purge
  ```

  `--uninstall-service` removes the AppImage-managed binaries, unit file, and marker while keeping configuration and data in `/var/lib/portmaster`.

  `--purge` removes the AppImage-managed service plus all Portmaster leftovers: `/usr/lib/portmaster`, `/var/lib/portmaster`, the systemd unit/drop-in, `/etc/default/portmaster`, and the current user's Portmaster config, cache, data, desktop entry, and icon under `~/.config`, `~/.cache`, and `~/.local/share`. It does not delete the AppImage file itself. It can be run instead of or after `--uninstall-service`.

  If your AppImage is saved as `portmaster.appimage`, run the purge command from the directory containing it as your normal user:

  ```bash
  ./portmaster.appimage --purge
  ```

  You can also use its full path, for example `/path/to/portmaster.appimage --purge`. The AppImage first prints a warning listing the existing system and user files that will be permanently deleted, then asks `Purge these Portmaster leftovers? [y/N]`. Nothing is removed unless you answer `y` or `yes`. After confirmation it prompts for authorization (`pkexec`, `lxqt-sudo`, or `run0`) to remove the system files, then removes your user files. Make sure you are using the latest release, which includes the `--purge` option.
- To skip automatic service integration (for example in a container or CI), set `PORTMASTER_APPIMAGE_SKIP_INTEGRATION=1`.
- To run the bundled core manually with sufficient privileges (for debugging), pass `portmaster-core` as the first argument (create `/var/lib/portmaster` first if needed):

  ```bash
  sudo mkdir -p /var/lib/portmaster
  sudo ./Portmaster-<VERSION>-x86_64.AppImage portmaster-core --log-dir=/var/lib/portmaster/log
  ```

## Linux Runtime Notes

- The AppImage is built with [`quick-sharun`](https://github.com/pkgforge-dev/Anylinux-AppImages) and uses the zero-dependency **`uruntime`** runtime.
- Required libraries (including WebKitGTK 4.1, GTK3, libsoup3, libayatana-appindicator, OpenGL/Mesa, and the dependencies of both `portmaster` and `portmaster-core`) are bundled in the AppImage, so you do not need to install Portmaster's dependencies on your distribution.
- `uruntime` supports both FUSE mounting and an extract-and-run fallback, so the AppImage works even in environments without FUSE.
- The AppImage is `x86_64` only; ARM64 and 32-bit builds are not supported.

## 📅 Release Status
- **⏳ Last Released On**: 2026-12-31 12:23:20 UTC
- **🔄 Last Run**: 2026-12-31 23:17:09 UTC
