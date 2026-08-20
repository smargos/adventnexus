# Getting this onto TestFlight — from Windows, without a Mac

Building an iOS app requires macOS. That is an Apple toolchain restriction and
there is no way around it. But **you do not need to own a Mac** — GitHub's
macOS runners will compile, sign and upload for you, and you drive the whole
thing from a browser.

Two stages. Stage 1 is free and takes 20 minutes. Stage 2 needs the $99
Apple Developer Program.

---

## Stage 1 — Prove it compiles (free, no Apple account)

This is the step to do first. It gives you a real Swift compiler without
spending anything, and it will surface the build errors I could not check from
Windows.

### 1. Put the code on GitHub

Install [Git for Windows](https://git-scm.com/download/win), then from this
folder:

```bash
git init && git add . && git commit -m "Advent Nexus client learning desk"
```

Create an empty repo on github.com (**private** is fine), then:

```bash
git remote add origin https://github.com/YOUR-ORG/advent-nexus-app.git && git branch -M main && git push -u origin main
```

### 2. Watch it build

Go to the **Actions** tab. `Build` runs automatically on push. It will:

- compile the whole app on macOS with Xcode 16
- boot an iPhone simulator, install and launch it
- capture screenshots in light and dark mode

**If it fails**, open the run, download the `build-log` artifact, and send me
the errors — I'll fix them. Expect this on the first run; that is what this
stage is for.

**If it succeeds**, download the `screenshots` artifact. That's your app,
actually running.

> **Cost:** macOS runner minutes bill at 10× on private repos. The free tier
> gives 2,000 minutes/month, so roughly 200 macOS minutes — about 30 builds.
> Public repos are unlimited. If you run out, make the repo public or add a
> spending limit.

---

## Stage 2 — TestFlight (needs the $99 membership)

### 1. Join the Apple Developer Program

[developer.apple.com/programs](https://developer.apple.com/programs/) — $99/year.

Enroll as an **Organization** so the seller name reads "Advent Nexus" rather
than your personal name. That needs a **D-U-N-S number** (free from Dun &
Bradstreet, a few days). **Start this first** — it is the long pole. Individual
enrollment is same-day if you'd rather test now and switch later.

Note your **Team ID** from Membership Details — a 10-character string.

### 2. Create a signing certificate — on Windows, with OpenSSL

Normally you'd do this in Xcode. You can do it with OpenSSL instead. Git for
Windows already includes it — use Git Bash:

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout an.key -out an.csr -subj "/emailAddress=YOUR@EMAIL.COM/CN=Advent Nexus/C=GB"
```

1. Go to **Certificates, Identifiers & Profiles → Certificates → +**
2. Choose **Apple Distribution**
3. Upload `an.csr`, download the resulting `distribution.cer`

Convert it to a `.p12` bundle that CI can import:

```bash
openssl x509 -in distribution.cer -inform DER -out an.pem -outform PEM
```

```bash
openssl pkcs12 -export -inkey an.key -in an.pem -out an.p12 -passout pass:CHOOSE_A_PASSWORD -legacy
```

> Keep `an.key` safe. Lose it and the certificate is unrecoverable — you'd
> revoke and start over.

### 3. Register the App ID and provisioning profile

- **Identifiers → +** → App IDs → App → Bundle ID `com.adventnexus.strategy`
- **Profiles → +** → **App Store Connect** distribution → select that App ID
  and your new certificate → name it `AdventNexus AppStore` → download the
  `.mobileprovision`

### 4. Create an App Store Connect API key

In [App Store Connect](https://appstoreconnect.apple.com) → **Users and Access
→ Integrations → App Store Connect API → +**

- Access: **App Manager**
- Download the `.p8` (**one download only**), and note the **Key ID** and
  **Issuer ID**

### 5. Create the app record

App Store Connect → **Apps → +**

| Field | Value |
|---|---|
| Platform | iOS |
| Name | Advent Nexus |
| Bundle ID | `com.adventnexus.strategy` |
| SKU | `advent-nexus-strategy` |

### 6. Add the six secrets to GitHub

Repo → **Settings → Secrets and variables → Actions → New repository secret**.

Three of them are files that must be base64-encoded first. In Git Bash:

```bash
base64 -w0 an.p12 > an.p12.txt && base64 -w0 AdventNexus_AppStore.mobileprovision > profile.txt && base64 -w0 AuthKey_XXXXXXXXXX.p8 > key.txt
```

Then paste the contents of each `.txt` into the matching secret:

| Secret name | Value |
|---|---|
| `APPLE_CERT_P12` | contents of `an.p12.txt` |
| `APPLE_CERT_PASSWORD` | the password you chose in step 2 |
| `APPLE_PROVISIONING_PROFILE` | contents of `profile.txt` |
| `APPLE_TEAM_ID` | your 10-character Team ID |
| `ASC_KEY_ID` | Key ID from step 4 |
| `ASC_ISSUER_ID` | Issuer ID from step 4 |
| `ASC_KEY_P8` | contents of `key.txt` |

> That's seven rows — `APPLE_CERT_PASSWORD` is the one that isn't a file.

### 7. Run it

**Actions → TestFlight → Run workflow.**

Ten to fifteen minutes later the build appears in App Store Connect →
TestFlight. It'll sit in "Processing" for another 5–15 minutes.

### 8. Install on your iPhone

- Install **TestFlight** from the App Store
- In App Store Connect → TestFlight → **Internal Testing**, create a group and
  add yourself (internal testers need an App Store Connect user account, and
  get builds with **no review**)
- Accept the invite, install, open

For clients, use **External Testing** — up to 10,000 people by email or a
public link. External builds need a **Beta App Review**, usually under 24
hours, and only on the first build of each version.

---

## Timeline

| Step | Time |
|---|---|
| Stage 1 — push and compile | **20 minutes** |
| Fixing first-build errors | an hour or two |
| D-U-N-S number | 1–14 days |
| Apple org enrollment | 2–14 days |
| Certificates and secrets | 1 hour |
| First TestFlight build | 30 minutes |
| Internal testing | **immediate** |
| External testing | +24 hours for review |

---

## Alternatives, if you'd rather have a real Mac

| Option | Cost | Notes |
|---|---|---|
| **GitHub Actions** | free–$ | What's set up here. No Mac needed. |
| **Mac mini (used M1)** | ~£350 once | Pays for itself if you'll iterate a lot |
| **MacinCloud / MacStadium** | ~$25–60/mo | Remote desktop into a real Mac |
| **AWS EC2 Mac** | ~$0.65/hr | 24-hour minimum allocation — pricey for casual use |

If Advent Nexus is going to maintain this app, a used Mac mini is the sane
answer. For getting to TestFlight once, GitHub Actions is free and enough.

---

## When the build fails

It probably will, first time. I wrote ~14,000 lines of Swift without a
compiler. Download the `build-log` artifact from the failed run and send me the
errors — they'll be small things: a renamed API, an ambiguous type, a missing
import. The valuation engine is pure arithmetic and the least likely part to
break.
