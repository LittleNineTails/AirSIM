# AirSIM local backup — 2026-12-24

This branch is a self-contained snapshot of the AirSIM work that was local on the
operator host. It is intentionally on a backup branch, not on `main`.

## Contents

| Path | What it is |
|---|---|
| `bundles/airsim-client.bundle` | Full `LittleNineTails/AirSIM` local source/history, including remote-tracking branches and tags |
| `bundles/airsim-mu300.bundle` | Full `LittleNineTails/airsim-mu300` source/history and tags, **including R30 and the recovered R31 tag** |
| `bundles/airsim-mu300-community.bundle` | Full `StarryGuli/airsim-mu300-community` (main `8481a32`), community continuation with DCP charging support |
| `bundles/airsim-mu300-6.18.bundle` | Full 6.18 kernel/DSP adaptation repo, all 8 branches |
| `bundles/airsim-voble-mu300.bundle` | Full VoBLE gateway repo; includes the Bluetooth-off GATT retry fix (`68db2d3`) |
| `artifacts/airsim-ipa/` | Two unsigned iOS IPAs (0.9.8 build 208) |
| `artifacts/kernel/mu300-kernel-6.18-ntc-avg-online.tar.gz` | U30 Air 6.18.67 AirSIM kernel build artifact |
| `artifacts/kernel-6.18.67-audio/` | 6.18.67 audio modules + PD module + SHA256SUMS/KIT |
| `device/airsim-r30-device-tree.tar.gz` | Installed `luci-app-airsim 0.1.0-r30` files from the U30 Air, excluding user data/keys |
| `device/airsim-r30-package-files.txt` | File list used for the device tree |
| `docs/u30air-airsim-刷机教程.md` | Local host tutorial (historical; see caveats below) |
| `REDEPLOY_ASSESSMENT.md` | What can/cannot be redeployed on another U30 |
| `CHECKSUMS.sha256` | SHA-256 for everything above except this file |

The R30 device tree deliberately does **not** include
`/mnt/mu300-disk/extra/airsim/data` (pairing credentials, management state) or any
device-specific modem calibration/IMEI partition.

## Source inventory (for reference)

- `airsim-client`: 779 tracked files, 119,805 text lines; local branch `main`.
- `airsim-mu300`: 305 files, 42,424 lines; 3 local branches.
- `airsim-mu300-6.18`: 35 files, 2,779 lines; 8 local branches.
- `airsim-voble-mu300`: 21 files, 4,318 lines; 1 local branch.
- Total: **1,140 tracked files / 169,326 text lines / 13 local branches / 85 commits**.
- Additional host build artifacts under `/root/airsim-install` (about 2.4 GB, 32,664 files) are
  not in this branch; only the selected 6.18.67 kernel/audio artifacts listed above are.

## Restore the git history

Each bundle contains all refs. For example:

```sh
git clone bundles/airsim-client.bundle airsim-client-restored
git -C airsim-client-restored bundle verify ../bundles/airsim-client.bundle
# To restore the other repos, clone each bundle and check out the branch you need.
```

Bundles are self-contained; they do not require the original GitHub remotes. To
push a restored repo to your own GitHub account:

```sh
git -C airsim-client-restored remote add fork git@github.com:LittleNineTails/AirSIM.git
git -C airsim-client-restored push fork --all
git -C airsim-client-restored push fork --tags
```

## Immediate backup state

- All local branches and tags were pushed to the existing LittleNineTails forks.
- The AirSIM server upstream `kai-wu-cortex/airsim-mu300` currently returns 404.
  The local fork `LittleNineTails/airsim-mu300` and its tags remain available.
- Recovered R31 source: tag `v0.1.0-r31`, commit `f479d547a5e099be1c7b9fe488acf69ed1d4b09c`
  (tag object `47ff3b6af2ffc9fc86b77d938902a7dd749ec630`, tag message
  `R31 · U30 Air development preview`, 2026-12-18). It is now also pushed to
  `LittleNineTails/airsim-mu300`.
- The AirSIM client upstream `kai-wu-cortex/AirSIM` still returns 200.
- The fork's R30 tag exists, but it has no release assets; the historical
  one-line installer URLs therefore cannot be used as-is.

## Caveats

- The iOS IPAs are **unsigned**; they need the deployer's own Team, Bundle ID,
  provisioning profiles, and APNs configuration.
- `docs/u30air-airsim-刷机教程.md` describes the older
  `v2026.10.30.1` / R27 route; it is included for historical recovery, not as the
  current 6.18.67/R30 or R31 deployment procedure.
- The device tree is a file-level snapshot, not an `apk` package. Prefer building
  an APK from the backed-up R30 source when installing on another device.
- User data, modem calibration, IMEI, pairing keys, Tailscale state and Relay
  credentials are not included and must not be copied between U30 units.

## Community continuation (2026-12-29)

`StarryGuli/airsim-mu300-community` was cloned and backed up locally and as
`bundles/airsim-mu300-community.bundle`. Its required main branch is also pushed
to `LittleNineTails/airsim-mu300` as branch `community`, with tag
`community-2026-12-26` (commit `8481a320f2d0831f1e3e6060618e7a804fed5773`).
It shares the R31 base `f479d547a5e099be1c7b9fe488acf69ed1d4b09c` and adds
`feat(u30): support non-PD DCP charging with guarded 2A input limits`.
