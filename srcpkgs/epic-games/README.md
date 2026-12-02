# Epic Games Launcher for Void Linux

This local x86-64 glibc `xbps-src` template packages the Epic Games Launcher AppImage, a locally built Proton-CachyOS runtime, and the Discord bridge patch together as `epic-games`. There is no launcher-only build option. The package adds a command, menu entry, icon, and a handler declaration for `com.epicgames.launcher:` URLs without setting the default handler.

## Build

The [Epic installer endpoint](https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncher-x86_64.AppImage) redirects to the current AppImage. The template pins the versioned CDN target (`0.126.0+gcd2ec5e`) and its SHA-256 so a new release at the moving endpoint cannot silently change the build. No manual download is required. Share the recipe, not the proprietary AppImage or resulting XBPS.

The build verifies the checksum, keeps the AppImage intact, and reads the icon without running the launcher. Before building, stage the patched runtime as described below. The stock Proton release is not a substitute; the patch must be compiled into the helpers.

## Build and stage patched Proton-CachyOS

Build [Proton-CachyOS](https://github.com/CachyOS/proton-cachyos/tree/26827b131c93a1ef9e29f27e0260f1051fccbff5#building-proton) at tag `cachyos-11.0-20261015-slr` (commit `26827b131c93a1ef9e29f27e0260f1051fccbff5`) with the upstream SDK outside the XBPS chroot. From the Proton source checkout, set `patch` to the absolute path to `files/0001-honor-discord-bridge-for-non-steam-launches.patch` in this template and apply it before building:

```sh
git apply --check "$patch"
git apply "$patch"
```

Run `make redist` in the configured Proton build directory. Set `runtime` to the absolute path of the resulting directory containing `proton` and `files/`. Stage the archive from the `void-packages` checkout with both variables still set:

```sh
set -eu
srcdir="$PWD/hostdir/sources/epic-games-0.126.0"
mkdir -p "$srcdir"
stage=$(mktemp -d)
trap 'rm -rf -- "$stage"' EXIT

test -x "$runtime/proton"
cp -a -- "$runtime" "$stage/proton-cachyos-epic"
patch_hash=$(sha256sum "$patch")
printf 'source_commit=%s\npatch_sha256=%s\n' \
    26827b131c93a1ef9e29f27e0260f1051fccbff5 "${patch_hash%% *}" \
    > "$stage/proton-cachyos-epic/EPIC-BUILD-INFO"
archive="$srcdir/proton-cachyos-epic.tar.gz"
tar -czf "$archive" -C "$stage" proton-cachyos-epic
hash=$(sha256sum "$archive")
printf '%s\n' "${hash%% *}" > "$archive.sha256"
```

Use your configured host directory instead of `hostdir` if you have one. The archive checksum and build marker check consistency, not what source went into the executables. Keep an original copy outside the source cache.

## Build and install the combined XBPS

Enable `XBPS_ALLOW_RESTRICTED=yes` in your `xbps-src` configuration. For example, put it in `etc/conf.epic-games` and select that config with `-c`:

```sh
./xbps-src -c epic-games pkg epic-games
```

The build fails if the patched runtime archive or its checksum is missing; it does not fall back to the launcher-only package. After a successful build, install from the local repository:

```sh
sudo xbps-install --repository="$PWD/hostdir/binpkgs/nonfree" epic-games
```

The package installs the runtime archive and patch under `/usr/share/epic-games/proton-cachyos/`. It doesn't replace an existing AppImage or shortcuts, install EAC, change Secure Boot, activate the runtime, or modify any Wine prefixes. Test the patched runtime in a fresh prefix before pointing Epic at it and launching with `PROTON_DISCORD_BRIDGE=1`; an existing Automatic bridge service would mask the test.
