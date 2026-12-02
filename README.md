# eac-runit

An experimental, service-scoped `systemctl` adapter and runit service for the official Easy Anti-Cheat (EOS) Linux daemon on Void Linux. It translates a small set of service-management calls; it is not a systemd replacement or an anti-cheat bypass. It is not an official Epic or Void project.

Fortnite was reported to open on the original Void setup. Playing a match has not been verified. The runit adapter and the Secure Boot setup are separate: the adapter does not change firmware trust or satisfy EAC's boot-key checks.

## CachyOS EAC boot setup

The Void setup also used the CachyOS EAC kernel (`7.3.5-2-cachyos-eac` at the time) and tested a dedicated UEFI boot entry for the signed CachyOS EAC systemd-boot loader. Using systemd-boot does not mean running systemd as the init system; Void still used runit.

- Follow the [CachyOS EAC setup guide](https://wiki.cachyos.org/configuration/easy_anti_cheat/) for the signed kernel, loader, and official CachyOS EAC CA certificate. This repo does not install or redistribute them.
- If following the guide's firmware enrollment step, **append** the official CachyOS EAC CA (`CachyOS-EAC-CA.cer`) to the UEFI Secure Boot authorized signature database (`db`). This adds a trusted signer. Keep Secure Boot enabled and retain the existing keys; do not clear or replace them. If firmware offers no explicit append option, stop and consult the motherboard documentation. If dual-booting with BitLocker, have its recovery key available before changing firmware trust.
- Boot the dedicated CachyOS EAC entry. On the original machine it was `Boot0004`; the number varies by machine. After booting, check `efibootmgr` for `BootCurrent`, `uname -r` for the running kernel, and verify that Secure Boot is still enabled. If you enrolled the CA, confirm that `db` contains it alongside the original entries.

Switching to the dedicated loader alone did not resolve EAC error 206 in the earlier test. Fortnite later opened, but the exact change that resolved the error was not recorded, so CA enrollment should not be treated as a guaranteed fix.

## Void package template

[`srcpkgs/epic-games/`](srcpkgs/epic-games/) contains a local `xbps-src` recipe that packages the Epic Games Launcher together with Proton-CachyOS and the Discord bridge source patch. It requires a separately built, patched Proton runtime; the repository does not ship either binary or a finished XBPS. See the [build instructions](srcpkgs/epic-games/README.md). The package does not install this EAC adapter or switch your active Proton runtime.

## What the two scripts do

| File | Intended location | Purpose |
| --- | --- | --- |
| `systemctl` | `/usr/local/libexec/eac-runit/bin/systemctl` | Translates operations on `easyanticheat_eos.socket` to runit or manages that service's supervisor symlink. |
| `run` | `/etc/sv/easyanticheat_eos/run` | Owns the Linux abstract Unix `SOCK_SEQPACKET` listener `@easyanticheat_eos`. On activity it starts the official daemon and passes the listener as fd 3 with the usual `LISTEN_*` environment variables. It waits up to 10 seconds for `READY=1` from the daemon's PID via `NOTIFY_SOCKET`. |

The adapter only accepts `start`, `stop`, `restart`, `status`, `is-active`, `enable`, `is-enabled`, and `disable` for that one socket name. `--version` prints a compatibility response identifying the runit backend; it does not detect or install systemd. `enable` links the service into `/var/service`, where runit can start supervising it automatically. `disable` removes that link; it isn't a separate stop command. `is-active` checks the runit service, not daemon readiness or game acceptance.

## Deployment notes

- The original setup used x86-64 glibc Void Linux, runit with `/usr/bin/sv`, and Python 3.9 or later. Other distributions and musl are untested.
- The scripts assume the **genuine** executable is already installed as `/usr/local/bin/easyanticheat_eos`. Obtain it from the official [EAC Linux setup instructions](https://www.easy.ac/support/articles#linux-setup). This repo does not ship or patch the daemon.
- The launcher points the daemon at `/usr/local/libexec/eac-runit/lib` for `libsystemd.so.0`. If the library is not otherwise available to the daemon, provide a trusted, ABI-compatible build and its dependencies. No library is included, and supplying one is outside the scope of these scripts.
- On a fresh setup, review both scripts and the paths above before placing them there as root-owned executables. Keep their parent directories and the private library root-owned and not writable by unprivileged users. Do not overwrite an existing service, and do not run two supervisors for the same socket.
- Keep the adapter off the global `PATH`. If a setup command requires `systemctl`, scope the private `bin` directory to that invocation only. For interactive administration, use the full path:

  ```sh
  sudo /usr/local/libexec/eac-runit/bin/systemctl enable easyanticheat_eos.socket
  /usr/local/libexec/eac-runit/bin/systemctl status easyanticheat_eos.socket
  grep -F '@easyanticheat_eos' /proc/net/unix
  ```

  The listener can be active even when the daemon is not running. To take down an enabled service, stop it first, then disable it. These commands affect the service only, not the daemon installation or boot configuration.

## Local smoke checks

These commands run from the repository root without root access and do not touch the live service:

```sh
sh -n systemctl
python3 -c 'import ast; from pathlib import Path; ast.parse(Path("run").read_text())'
./systemctl --version
```

These are syntax and CLI checks, not an end-to-end daemon or game test. Do not publish installation logs or launcher traces: they can contain account or session tokens.
