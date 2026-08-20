# ANSTRATEGYAPP — handover

Everything needed to get this iPhone app onto TestFlight. The app is written and
complete; what remains is signing into two accounts and running a build.

**Time required: about one hour**, most of it waiting on a build.
**Skill required:** none beyond following instructions. No Swift knowledge needed.
**Mac required:** no — GitHub's macOS runners do the compiling.

---

## What this is

A native SwiftUI iPhone app for Advent Nexus clients: a strategy, valuation and
corporate finance curriculum plus a working discounted cash flow modeller.

| | |
|---|---|
| Swift files | 65 |
| Lines | ~19,600 |
| Tracks / lessons | 23 / 86 |
| Quiz questions | 231 |
| Reference entries | 190 |
| Dependencies | none — pure SwiftUI + Foundation |
| Deployment target | iOS 17.0, iPhone, portrait |
| Bundle ID | `com.adventnexus.strategy` |

**It has never been compiled.** It was written on Windows, where no Swift/iOS
toolchain exists. Static analysis is clean — no duplicate declarations, all
cross-references resolve, all symbols defined — but expect real compile errors on
the first build. That is normal and expected, not a sign something is wrong.

---

## Step 1 — Publish to GitHub (5 minutes)

Sant has a Windows machine with the project at
`Desktop\ALL\Advent Nexus\Apps Claude`. A clean export of exactly the tracked
files sits alongside it at `Desktop\ALL\Advent Nexus\AN-App-Upload` (82 files).

**Option A — browser, no tools needed**

1. github.com/new → name `advent-nexus-app` → **Private** → Create
2. Click **uploading an existing file**
3. Select everything inside `AN-App-Upload` and drag it in
4. Commit

**Option B — command line**

```bash
cd "C:\Users\SM\OneDrive\Desktop\ALL\Advent Nexus\Apps Claude"
gh auth login
gh repo create advent-nexus-app --private --source . --remote origin
git push -u origin main
```

Either way, `.github/workflows/build.yml` runs automatically on push. It compiles
for the simulator, boots an iPhone, launches the app and captures screenshots —
no Apple account, certificates or secrets needed for this stage.

## Step 2 — Get the build green

Open **Actions**. If the run fails, download the `build-log` artifact. The errors
will be ordinary Swift compile faults — a renamed API, an ambiguous type, a
missing import. Fix, push, repeat until green.

Highest-risk areas, in order:
1. **Swift Charts** usage in `Views/Workspace/ValuationCharts.swift` and
   `SensitivityView.swift` — axis and mark API details
2. **App Intents** in `Services/Shortcuts.swift` — `ProvidesDialog` /
   `ShowsSnippetView` conformances
3. **Core Spotlight** in `Services/SpotlightIndexer.swift`

Lowest risk: `Workspace/ValuationEngine.swift` and `Scenario.swift` are pure
Foundation arithmetic with no platform API surface.

## Step 3 — Apple Developer (10 minutes once membership is active)

Sant enrolled as an **Individual** on 17 Aug 2026. Confirm it shows a Team ID at
developer.apple.com before starting.

A private key and CSR are **already generated** at
`Desktop\ALL\Advent Nexus\AN-App-Signing`. Do not create new ones — use these.

1. **Certificates → + → Apple Distribution** → upload
   `advent-nexus-distribution.csr` → download the `.cer`
2. **Identifiers → +** → App ID, explicit, `com.adventnexus.strategy`, no
   capabilities
3. **Profiles → +** → App Store Connect distribution → name it
   `AdventNexus AppStore` → download the `.mobileprovision`
4. **App Store Connect → Users and Access → Integrations** → new key with
   **App Manager** access → download the `.p8` (one download only) and note the
   **Key ID** and **Issuer ID**
5. **App Store Connect → Apps → +** → iOS, name `Advent Nexus`, bundle
   `com.adventnexus.strategy`, SKU `advent-nexus-strategy`

Put all four downloads into `AN-App-Signing`, then in Git Bash:

```bash
cd "/c/Users/SM/OneDrive/Desktop/ALL/Advent Nexus/AN-App-Signing" && bash prepare-secrets.sh
```

That produces three base64 files and prints the secret names.

## Step 4 — Secrets and upload

Repo → Settings → Secrets and variables → Actions. Add seven:

| Secret | Source |
|---|---|
| `APPLE_CERT_P12` | `1-APPLE_CERT_P12.txt` |
| `APPLE_CERT_PASSWORD` | the password chosen in step 3 |
| `APPLE_PROVISIONING_PROFILE` | `2-APPLE_PROVISIONING_PROFILE.txt` |
| `ASC_KEY_P8` | `3-ASC_KEY_P8.txt` |
| `APPLE_TEAM_ID` | developer.apple.com → Membership |
| `ASC_KEY_ID` | from the `.p8` filename |
| `ASC_ISSUER_ID` | App Store Connect → Integrations |

Then **Actions → TestFlight → Run workflow**. Ten to fifteen minutes later the
build appears in App Store Connect → TestFlight, processes for another 5–15, and
is installable.

Internal testers get builds with **no review**. External testers (clients, up to
10,000) need a Beta App Review, usually under 24 hours, on the first build of
each version.

---

## Reference

| Document | Contents |
|---|---|
| `README.md` | Architecture, content model, branding |
| `TESTFLIGHT.md` | Fuller version of steps 1–4, with the Windows OpenSSL route |
| `APP_STORE.md` | Store metadata, and reviewer notes written to pre-empt a Guideline 4.2 challenge |
| `.claude/skills/anstrategyapp/` | Conventions and invariants for editing content |

## Two things not to change without reading first

1. **Guideline 4.2.** Apple rejects apps that are packaged reading material. The
   valuation workspace, PDF export, spaced repetition and Spotlight integration
   exist to clear that bar. Lead store copy with the tools, not the curriculum.
2. **`.gitattributes` forces LF.** CRLF in the workflow files makes bash on the
   macOS runner fail with `$'\r': command not found`.
