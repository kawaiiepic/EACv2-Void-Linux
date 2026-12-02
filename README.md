# eac-runit

An experimental, service-scoped `systemctl` adapter and runit service for the official Easy Anti-Cheat (EOS) Linux daemon on Void Linux. It translates a small set of service-management calls; it is not a systemd replacement or an anti-cheat bypass. It is not an official Epic or Void project.

Fortnite was reported to open on the original Void setup. Playing a match has not been verified. The adapter does not change firmware trust, Secure Boot, or EAC's boot-key checks, and is not a fix for EAC error 206.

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
