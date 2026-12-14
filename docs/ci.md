# Continuous integration

Two workflows in `.github/workflows/`:

| Workflow | Runs on | When | What |
|---|---|---|---|
| `ci.yml` (required) | GitHub-hosted Ubuntu | every push to main/master, every pull request, by hand | secret scan, protocol vectors, relay tests and type check, CLI tests on Python 3.11 to 3.14, FHIR terminology and examples, end to end with a real Medplum, workflow and compose checks |
| `macos.yml` | your self-hosted Mac | only by hand (Actions → "macOS (self-hosted)" → Run workflow) | Swift core tests, app builds, translation check, Swift device → relay → processor, and the Simulator test with real HealthKit data |
| `testflight.yml` | your self-hosted Mac | only by hand (Actions → "TestFlight (self-hosted)" → Run workflow) | archives the app (Release, team 6AGVNF7VA2) and uploads it to App Store Connect for TestFlight |

Make the `ci.yml` jobs required checks in the branch protection rules. `macos.yml` is never required:
it needs your Mac to be on.

When the repository goes public, also enable Settings → Code security → **Private vulnerability
reporting**: [SECURITY.md](../SECURITY.md) sends reporters to Security → Report a vulnerability, which
only appears once it is on.

## Jobs in `ci.yml`

| Job | Checks |
|---|---|
| Secret scan | gitleaks over the full history, with `.gitleaks.toml` (default rules; the published test keys in `spec/vectors/` and one false positive in `Keys.swift` are allowed). |
| Protocol test vectors | `spec/tools/gen_vectors.py --check`: the vectors regenerate identically. |
| Relay | `vitest` (spec vectors and relay behaviour) and `tsc --noEmit` in `worker/`. |
| CLIs | `python -m unittest discover -s cli/tests` on 3.11, 3.12, 3.13 and 3.14, with Medplum's validator installed so the mapping is validated too. Includes the checks that the FHIR terminology, examples and `docs/fhir-mapping.md` match the mapper. |
| FHIR | `tools/fhir_terminology.py --check`, `tools/fhir_examples.py --check`, and every terminology and example file through the validator. |
| End to end | Starts the local Medplum stack (`medplum/`, throwaway passwords) and its test project, then `cli/tests/test_e2e_local.py`: invite, enrol, uploads (out of order, repeated), pull and verify, build, FHIR map, validate, load, read back, a deletion travelling to Medplum, retiring a device. The Swift device part is skipped on Linux. |
| Checks | actionlint (with shellcheck) on the workflows, JSON files parse, the Medplum compose file resolves. |

No job in `ci.yml` needs a secret. Third-party actions are pinned to commit SHAs.

## The self-hosted Mac runner

1. In the repository: Settings → Actions → Runners → New self-hosted runner → macOS, ARM64. Follow the
   download and `./config.sh` steps; keep the default labels (`self-hosted`, `macOS`, `ARM64`).
2. Run it as your user: `./run.sh` in Terminal, or `./svc.sh install` (a LaunchAgent). The Simulator
   belongs to the user the runner runs as. For `testflight.yml`, which signs with your login keychain, a
   LaunchAgent must run in your login session: `svc.sh install` writes `SessionCreate = true` into
   `~/Library/LaunchAgents/actions.runner.<owner>-<repo>.<name>.plist`, which gives the runner its own
   security session where `codesign` fails with `errSecInternalComponent`. Remove it, then restart:
   `plutil -remove SessionCreate <that plist> && ./svc.sh stop && ./svc.sh start`.
   The repository is public, so keep Settings → Actions → General → "Approval for running fork pull
   request workflows" at **Require approval for all external contributors**: a fork's pull request could
   otherwise change a workflow to run on this Mac.
3. The Mac needs Xcode with an iOS Simulator runtime, **with its first-launch components installed**:
   `sudo xcodebuild -runFirstLaunch` once, and again after every Xcode or macOS update
   (`xcodebuild -checkFirstLaunchStatus` exits 0 when they are current). Without them Xcode cannot start
   the UI test runner: the run ends with "failed to bless service hub" and "The test runner hung before
   establishing connection". The workflow checks this first.
4. Python 3.11 or later as `python3`, and Docker only if you want the FHIR steps. Node is installed by
   the workflow.
5. Optional FHIR steps: create the Medplum test project once on that Mac
   (`cd medplum && python3 setup.py init && docker compose up -d && python3 setup.py project --test`),
   then set the repository variable `HKA_E2E_FHIR_ENV` (Settings → Secrets and variables → Actions →
   Variables) to the full path of the `.env.test` it wrote. Without it, the FHIR steps are skipped.

The Simulator test installs the app fresh, writes a known day of data into that Simulator's Health store
(the app's own samples only; earlier seed data is removed first) and runs for about ten minutes.

## TestFlight

`testflight.yml` archives `com.agentic.hka` with build number = the workflow's run number (an optional
input sets the version testers see) and uploads it with `xcodebuild -exportArchive` (method
`app-store-connect`, destination `upload`). Signing is cloud-managed through an App Store Connect API key, so
no certificate or profile is kept in the repository or on the runner. Once:

1. App Store Connect → Apps → **+** → New App: iOS, bundle ID `com.agentic.hka` (team 6AGVNF7VA2). The
   first archive with `-allowProvisioningUpdates` registers the App ID with HealthKit; or register it by
   hand at developer.apple.com with the HealthKit capability (background delivery included).
2. Users and Access → Integrations → App Store Connect API → Team Keys: generate a key with the **Admin**
   role (cloud-managed distribution signing needs it) and download the `.p8` (it can be downloaded once).
3. Repository secrets (Settings → Secrets and variables → Actions): `ASC_KEY_ID` (the key ID),
   `ASC_ISSUER_ID` (the issuer ID above the key list) and `ASC_KEY_P8` (the whole text of the `.p8`).

It runs on the same self-hosted Mac as `macos.yml`. The key is written to the job's temporary folder and
deleted at the end, whatever the result. Each build asks about export compliance in App Store Connect
until the app declares `ITSAppUsesNonExemptEncryption`; the app encrypts with age and signs with P-256,
so answer that for your situation. TestFlight builds expire after 90 days.

## Running the same checks locally

```sh
.venv/bin/python spec/tools/gen_vectors.py --check
(cd worker && npx vitest run && npx tsc --noEmit)
.venv/bin/python -m unittest discover -s cli/tests
.venv/bin/python tools/fhir_terminology.py --check && .venv/bin/python tools/fhir_examples.py --check
(cd ios/HKACore && swift test)

# end to end; the FHIR part needs the Medplum test project (see medplum/README.md)
HKA_E2E=1 HKA_NODE_BIN="$(dirname "$(command -v node)")" \
  .venv/bin/python -m unittest discover -s cli/tests -p test_e2e_local.py

# Simulator with real HealthKit data (needs `xcodebuild -checkFirstLaunchStatus` to exit 0)
HKA_E2E_SIM=1 HKA_NODE_BIN="$(dirname "$(command -v node)")" \
  .venv/bin/python -m unittest discover -s cli/tests -p test_e2e_simulator.py
```
