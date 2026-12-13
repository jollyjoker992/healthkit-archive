# Health Backup (iOS)

The device side of [../spec/README.md](../spec/README.md): reads Apple Health, encrypts each batch on the
phone with `age` to the processors the member chose, signs it with a Secure Enclave key, and
uploads it to the relay.

```
HKACore/            Swift package, builds and tests on macOS
  Encoding, Keys, Documents     spec sections 1-5 (b64u, instants, P-256, invite/card/grant/manifest)
  Age, Gzip                     encrypt-only age v1 writer (X25519), gzip
  DeviceStore, SyncEngine       state, outbox, sealing, upload rules (spec 4.2, 4.3 device rules)
  RelayClient                   relay calls, error classification (spec 6.2)
  HealthKitSource               HealthKit -> records (spec/records.md), catalog of read types
  hka-swift-device              command-line stand-in for the app, used in end-to-end tests
App/                SwiftUI app: onboarding, status, processors, QR scanning, background work
AppSupport/         Info.plist additions, entitlements (HealthKit, background delivery)
HealthBackup.xcodeproj
```

## Build and test

```sh
cd ios/HKACore && swift test     # vectors, age output decrypted by the age CLI and pyrage, sync engine, serializer
xcodebuild -project ios/HealthBackup.xcodeproj -scheme HealthBackup -sdk iphonesimulator \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= build
```

The cross-language end-to-end test (`cli/tests/test_e2e_local.py`) runs `hka-swift-device` against the
real Worker under `wrangler dev` and decrypts its batches with the Python processor.

The Simulator end-to-end test (`cli/tests/test_e2e_simulator.py`, UI tests in `UITests/`) runs the real
app: `App/DebugSeed.swift` writes a known day into the Simulator's Health store (steps, heart rate, sleep
stages, a running workout with a GPS route, a pickleball workout, weight, blood pressure, glucose, VO2 max,
water, a mindful session), the UI test allows Health access in the system sheet, and the app enrols, reads
HealthKit and uploads; the processor and Medplum must then hold exactly the seeded values. A second step
deletes the weigh-in in Health and taps Back Up Now; the deletion must reach Medplum. It needs Xcode's
first-launch components (`sudo xcodebuild -runFirstLaunch`; see [docs/ci.md](../docs/ci.md)).

Debug builds read these launch variables (all compiled out of release builds), so every screen can be
captured with `xcrun simctl io <sim> screenshot` without tapping:

| Variable (prefix `SIMCTL_CHILD_`) | Effect |
|---|---|
| `HKA_DEBUG_INVITE`, `HKA_DEBUG_CARD` | Enrol with the invite and add the cards (space-separated; may be empty) |
| `HKA_DEBUG_PREFILL` | Open the Join screen for this invite without enrolling |
| `HKA_DEBUG_SCREEN` | `scan-invite`, `scan-card`, `add-card` (card from `HKA_DEBUG_CARD2`), `processor`, `details` (Backup Details), `bottom` (its end), `uploads`, `health-hint`, `about`, `how-it-works`, `upload-kinds`, `resend`, `start-over`, `error` |
| `HKA_DEBUG_REMOVE`, `HKA_DEBUG_REJECT` | Open the remove dialog on the processor screen; show the invalid-code message in the scanner |
| `HKA_DEBUG_SEED` | `1`: write the test day into HealthKit (removing earlier seed data first); `delete-weight`: delete the seeded weigh-in. `probe:<type>,…,read:<from>-<to>`: only request authorization for those types (HealthKit aborts at once on a type an app may not request; used to find that correlations cannot be requested). Debug builds also carry a Health *write* description for this; release builds never ask to write. |

## Languages

English and Vietnamese. Strings live in `App/Localizable.xcstrings`; the app name and permission prompts
in `App/InfoPlist.xcstrings`. Every user-facing string is a single literal (never concatenated) so the
compiler extracts it. Names, fingerprints and relay error codes are shown as they are; stop reasons
written by `HKACore` stay English and appear only as a detail under a translated explanation.

After changing UI text, build and check that every string has a translation:

```sh
python3 ios/tools/check-strings.py <derived data folder>   # the -derivedDataPath you built with
```

To see the app in Vietnamese in the Simulator: `xcrun simctl launch <sim> com.agentic.hka -AppleLanguages "(vi)" -AppleLocale vi_VN`.

## On a phone

1. The project signs as `com.agentic.hka` with the paid team 6AGVNF7VA2 (Hieu Pham, Individual). To build
   under another team, set your team and a bundle identifier you own, and enable the HealthKit capability
   with background delivery. Changing the bundle identifier makes a different app: its keychain is empty,
   so a phone that switches gets a new device key and has to enrol again. Apple lists HealthKit as
   available to free accounts (Personal Team) too
   ([supported capabilities](https://developer.apple.com/help/account/reference/supported-capabilities-ios));
   free signing lasts 7 days, and a free profile does include background delivery (checked 2026-11-27).
2. Distribute to family phones with ad hoc or TestFlight (see docs/design.md 3.7; TestFlight builds stop
   after 90 days, and the daily heartbeat makes that visible in `hka status`).
   `.github/workflows/testflight.yml` archives and uploads a TestFlight build (docs/ci.md, "TestFlight").

### Sideloading with SideStore (free Apple Account)

A free account signs for 7 days, so SideStore has to re-sign Health Backup every week. What it takes, found
when the first sideloaded build expired unrefreshed (2026-11):

- SideStore 0.7 with four patches (upstream 0.7 nightly lacks them): the HealthKit capability (`HK421J6T7P`)
  allowed for free teams, so the profile carries the HealthKit entitlements; `<Mac OS X;` instead of `<macOS;`
  in `X-MMe-Client-Info`, which Apple's sign-in has answered with HTTP 503 since 2026-11-20 (SideStore
  issue #1745); a pairing file holding both Remote Pairing and Lockdown credentials (what iloader writes)
  read as Remote Pairing instead of rejected as ambiguous; and that file loaded on a fresh install.
  SideStore 0.6.x and older cannot sign in at all any more. 0.6.3 also blocked its main thread downloading
  the developer disk image at every launch, so iOS killed it in the background.
- In SideStore, turn off On-Device Anisette (its provisioning gets HTTP 401 from Apple) and keep a remote
  anisette server.
- If the Apple Account belongs to several developer teams, choose the Personal Team when SideStore asks, and
  keep it: the team ID is part of the bundle ID (`com.agentic.hka.<TEAM>`), so another team installs a
  different app, which is a new device. iloader cannot choose a team (it takes the first), so use it only to
  get SideStore onto the phone and to place the pairing file; SideStore then re-signs itself under the
  chosen team. Install or update apps, SideStore included, through SideStore's **+**.
- Update Health Backup by installing the new IPA over the old one in SideStore; never delete it first
  (that deletes the device key).
- Refresh: LocalDevVPN installed, and a Shortcuts automation (Time of Day, daily, Run Immediately): Set VPN
  LocalDevVPN to Connected, Wait 5 s, SideStore Refresh All Apps. A refresh of Health Backup and SideStore
  takes about 5 s, well within the time a shortcut gets in the background. iOS Background App Refresh alone
  is not enough: it stops launching an app that is never opened, and the VPN must be up.
- A refresh needs an Apple sign-in. If Apple asks for a new verification code, the background refresh fails
  until someone signs in again in SideStore. SMS codes are rate limited (`-28248`); a trusted-device code is
  not.

### Checks that need a real device

These cannot be verified in the simulator or on a Mac:

- Secure Enclave signing works in the background while the phone is locked (key created with
  `AfterFirstUnlockThisDeviceOnly`).
- Background uploads continue after the app is suspended, and outbox files are readable while locked.
- HealthKit observer wakes and background delivery actually trigger sealing (only while unlocked).
- A full-history backfill on a phone with years of data: duration, battery, batch sizes.
- A sample deleted in Health disappears from its day folder after `hka run`.
- Adding a second processor and "Re-send all history" gives it the older data.
- Reinstalling the app makes it a new device (the old key is deleted on first launch).
