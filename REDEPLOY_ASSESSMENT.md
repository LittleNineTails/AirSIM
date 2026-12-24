# Can the local AirSIM be redeployed on another U30?

## Short answer

**Yes for the source code, and conditionally yes for another U30 Air that is
already prepared with the same firmware/kernel.** It is **not a turnkey clone**
for an arbitrary U30: you need root/unlock, matching firmware/kernel/audio,
device-specific modem calibration, new AirSIM pairing, and your own iOS
signing/APNs/Relay resources.

## What the backup contains

- Complete source history for the four AirSIM repositories.
- The installed R30 server package file tree from the current U30 Air.
- A 6.18.67 AirSIM/DSP kernel build (`ntc-avg-online`) and matching 6.18.67
  audio/PD modules.
- Two unsigned iOS IPAs.
- The local flashing tutorial (historical).

The recovered R31 source is included as tag `v0.1.0-r31`, commit
`f479d547a5e099be1c7b9fe488acf69ed1d4b09c`. It adds guarded 5.4 charging
controls and 6.18.67 DSP support. Like R30, it has no release assets in the
surviving forks; build an APK from source.

It does **not** contain the original R30 or R31 `.apk` release packages, because
the upstream `kai-wu-cortex/airsim-mu300` repository is now 404 and the surviving
forks have no release assets. Build an APK from the backed-up source, or use
the file-level device tree only as a last-resort recovery copy.

## Tested current combination

- Device: ZTE U30 Air, aarch64.
- System: MU-300 `v2026.12.08.1`, OpenWrt 25.12.6.
- Kernel: 6.18.67.
- AirSIM: `luci-app-airsim 0.1.0-r30`.
- AirSIM's official 6.18 support is still experimental; upstream only validated
  U30 Air on 5.4.254. The local 6.18.67 adaptation has been run on this unit.
- Current installed package is 23 MiB; the AirSIM data directory is small and
  must be treated as device-specific.

## Another U30 Air: two paths

### A. Same hardware and same firmware/kernel (recommended lab path)

Works if the second unit is a U30 Air with the same `v2026.12.08.1` /
OpenWrt 25.12.6 base and the same boot/root preparation.

1. Back up that unit's own `prodnv`, modem calibration, IMEI and boot-chain
   partitions before touching anything. Do not restore another unit's backups.
2. Install the AirSIM 6.18.67 Image from
   `artifacts/kernel/mu300-kernel-6.18-ntc-avg-online.tar.gz`, plus the matching
   `ump9620-tcpc.ko` and audio modules from
   `artifacts/kernel-6.18.67-audio/`.
3. Install the R30/R31 server package. Because no official `.apk` is in the backup,
   rebuild it from `airsim-mu300` R30/R31 source, or restore the file-level device
   tree only as a controlled recovery procedure. The tree is not an `apk`.
4. Configure AirSIM on the new unit and generate a **new pairing code**.
5. Rebuild/sign the iOS app with your own Team/Bundle ID, or re-sign the unsigned
   IPA with your profiles; use your own APNs/Cloudflare Relay if cloud mode is
   required.
6. Verify DSP reservation, audio endpoints, one local call, one two-way call,
   SMS, reboot/cold-boot recovery, and rollback.

### B. Different U30 firmware/kernel

Not a copy-and-run. The 6.18.67 kernel, DSP reservation, audio modules, PD
module and AirSIM package must match the target kernel/config. A U30 Air on 5.4
needs the 5.4 audio package (and was the upstream-validated route); a different
6.18 point release or 7.x needs a matching rebuild. The kernel build repo pins
external `mu300-linux` / `mu300-audio` sources and verifies official release
hashes, so a rebuild also needs those sources/artifacts to remain available.
Do not mix Image/modules from another kernel.

## What cannot be copied

- `prodnv`, IMEI, modem calibration, serials, MACs and product NV data.
- AirSIM pairing/management data under
  `/mnt/mu300-disk/extra/airsim/data` (pairing credentials, device identity).
- Tailscale state, APNs keys, Cloudflare Worker secrets, Dashboard tokens, and
  Apple signing identities.
- The existing R30 package's exact device-side data; use a new pairing.

## Code-build prerequisites

- Server: Go/OpenWrt SDK, release/signing tooling from `airsim-mu300`; R30
  source is backed up, but no `.apk` artifact is included.
- Kernel: ARM64 build host/Docker plus the pinned upstream kernel/audio source
  commits. The local 6.18.67 artifacts cover the currently tested combination;
  rebuilds need the pinned sources.
- iOS: macOS/Xcode, an Apple Developer Team, unique Bundle ID/profiles, APNs
  configuration, and a Relay deployment if cloud mode is used. The IPAs here are
  unsigned and cannot be installed or uploaded to TestFlight as-is.
- Android/VoBLE: Android build tooling and a local VoBLE gateway if that mode is
  required.

## Risks and limits

- 6.18 + R30 is experimental; long calls, SMS, cold boot, and other U30 units
  have not all been jointly accepted.
- Bootloader/AVB and DSP reservation changes are model/firmware-specific.
- Because the server upstream and its release assets are gone, keep this backup
  and build an `.apk` before relying on another unit.
- The historical tutorial in `docs/` targets the older R27 route; follow the
  current R30/6.18 docs in the repo instead.

## Bottom line

- **Code backup: complete.**
- **Same-model/same-firmware U30 Air redeploy: possible with the backed-up
  kernel, audio modules, R30 source/device tree, and new signing/pairing.**
- **A new stock U30: possible only with extra boot/root, matching firmware,
  build/release and provisioning work; not a direct copy.**
