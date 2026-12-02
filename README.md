# Easy Anti-Cheat on Void Linux (runit)

`eac-runit` gives Epic’s Linux Easy Anti-Cheat (EOS) daemon the socket activation it expects, without replacing Void’s runit init system. This is an unofficial compatibility adapter, not an anti-cheat bypass. Fortnite opened on the test machine; playing a match was not verified.

| Looking for… | Start here |
| --- | --- |
| Epic’s EAC setup executable | [Download `easyanticheat_eos_setup` for Linux x86-64](https://modules-cdn.eac-prod.on.epicgames.com/service/linux_x64/easyanticheat_eos_setup) |
| The runit service and `systemctl` adapter | [Set up the runit service](#set-up-the-runit-service) |
| The signed kernel, bootloader, and CA | [CachyOS EAC and Secure Boot](#cachyos-eac-and-secure-boot) |
| Epic Games Launcher and patched Proton | [Void package template](#void-package-template) |

## Set up the runit service

The tested setup used **x86-64 glibc Void Linux**, runit (`/usr/bin/sv`), and Python 3.9 or later. Musl and other distributions are untested.

1. **Download Epic’s installer.** Get [`easyanticheat_eos_setup` for Linux x86-64](https://modules-cdn.eac-prod.on.epicgames.com/service/linux_x64/easyanticheat_eos_setup). This is the **installer**, not the daemon. This repo does not include or patch either binary.
2. **Review and place the two scripts.** Install them as root-owned executables. Keep their parent directories and any private library root-owned and not writable by unprivileged users. Don’t overwrite an existing service or run two supervisors for this socket.

   | Script | Install path | What it does |
   | --- | --- | --- |
   | [`run`](run) | `/etc/sv/easyanticheat_eos/run` | Listens on `@easyanticheat_eos` and starts the daemon on demand. |
   | [`systemctl`](systemctl) | `/usr/local/libexec/eac-runit/bin/systemctl` | Translates commands for `easyanticheat_eos.socket` into runit operations. |

   If the daemon cannot find `libsystemd.so.0`, it can load a trusted, ABI-compatible build from `/usr/local/libexec/eac-runit/lib`. No library is included here.
3. **Install the daemon.** Follow the [official EAC Linux setup instructions](https://www.easy.ac/support/articles#linux-setup). The `run` script expects the installed daemon at `/usr/local/bin/easyanticheat_eos`. If the installer needs `systemctl` on `PATH`, add the adapter’s private `bin` directory for that invocation only.
4. **Enable and check the listener.** Use the adapter’s full path for administration. Keep it off your global `PATH`.

   ```sh
   sudo /usr/local/libexec/eac-runit/bin/systemctl enable easyanticheat_eos.socket
   /usr/local/libexec/eac-runit/bin/systemctl status easyanticheat_eos.socket
   grep -F '@easyanticheat_eos' /proc/net/unix
   ```

   An active listener does not mean the daemon is already running or that EAC has accepted the game launch. To take the service down, `stop` it before `disable`; `disable` only removes the supervisor symlink.

### How socket activation works

The runit script listens on an abstract Unix `SOCK_SEQPACKET` socket. When a client connects, the script starts the daemon, passes the socket as fd 3 using `LISTEN_*`, and waits up to 10 seconds for `READY=1` from that daemon’s PID via `NOTIFY_SOCKET`.

The adapter accepts `start`, `stop`, `restart`, `status`, `is-active`, `enable`, `is-enabled`, and `disable` for `easyanticheat_eos.socket` only. Its `--version` output is a compatibility response that identifies the runit backend; it does not detect or install systemd.

## CachyOS EAC and Secure Boot

This is **separate from the runit service**. The adapter does not change firmware trust or satisfy EAC’s boot-key checks. The test machine ran Void with the `7.3.5-2-cachyos-eac` kernel and a dedicated UEFI entry for the signed CachyOS EAC systemd-boot loader. Using systemd-boot does not change Void’s init system.

1. Follow the [CachyOS EAC guide](https://wiki.cachyos.org/configuration/easy_anti_cheat/) for the signed kernel, loader, and official CA. This repo does not install or distribute them.
2. If following the guide’s enrollment step, **append** `CachyOS-EAC-CA.cer` to UEFI Secure Boot’s authorized signature database (`db`). Keep Secure Boot enabled and retain the existing keys. If firmware only offers to clear or replace keys, stop and consult the motherboard documentation. If you use BitLocker, have your recovery key handy before changing firmware trust.
3. Boot the dedicated CachyOS EAC entry. After reboot, check `efibootmgr` for `BootCurrent`, `uname -r` for the running kernel, and verify that Secure Boot is still enabled. If you enrolled the CA, confirm it appears in `db` alongside the original entries.

Switching loaders alone did not fix EAC error 206 in the earlier test. Fortnite later opened, but the exact change that resolved the error was not recorded. Don’t treat CA enrollment as a guaranteed fix.

## Void package template

The [`epic-games` template](srcpkgs/epic-games/README.md) packages the launcher AppImage, a separately built Proton-CachyOS runtime, and the Discord bridge patch in one XBPS. It does not install the runit adapter or switch your active Proton runtime. The repo contains the recipe and patch, not the binaries or a finished package.

## Local smoke checks

From the repository root, run these without `sudo`. They check syntax and the adapter CLI without touching the live service:

```sh
sh -n systemctl
python3 -c 'import ast; from pathlib import Path; ast.parse(Path("run").read_text())'
./systemctl --version
```

Do not publish full installation logs or launcher traces: they can contain account or session tokens.
