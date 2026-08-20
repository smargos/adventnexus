# App Store submission pack

Ready-to-paste metadata for App Store Connect, plus the reviewer notes that
address the one guideline this app could plausibly be challenged on.

---

## The rejection risk, and how the app answers it

**Guideline 4.2 — Minimum Functionality.** Apple rejects apps that are
essentially packaged reading material, a repackaged website, or a thin content
wrapper. A "learn about strategy" app is exactly the shape that gets caught.

The app answers this with four categories of genuine, native functionality:

| Feature | Why it clears 4.2 |
|---|---|
| **Valuation workspace** | Users create, edit, save and export their own documents. A full DCF engine with forecast build, CAPM/WACC, dual terminal-value methods, equity bridge, 5×5 sensitivity grid and automated diagnostics. This is user-generated content and real computation, not content delivery. |
| **PDF report generation** | Renders a formatted A4 one-pager via `UIGraphicsPDFRenderer` and hands it to the share sheet. A tangible output the user takes away. |
| **Spaced repetition** | SM-2 scheduler with per-card ease, interval and lapse tracking. Persistent adaptive state that changes what the app shows tomorrow. |
| **System integration** | Core Spotlight indexing of all 190 reference entries and 86 lessons, three App Intents / Siri shortcuts, share sheet, file import/export, haptics. The app extends iOS rather than sitting inside a webview. |

Plus 10 interactive calculators, 231 scored quiz questions with explanations, progress
and streak tracking, bookmarks and per-lesson notes.

**Framing matters.** Lead the description with the tools, not the reading. The
current description below does this deliberately.

---

## App Store Connect fields

### Name (30 char max)
```
Advent Nexus
```

### Subtitle (30 char max)
```
Valuation & strategy toolkit
```

### Promotional text (170 char max)
```
Build a full DCF on your own numbers, look up any formula in seconds, and learn the strategy and finance behind both — with review that makes it stick.
```

### Description
```
Advent Nexus is a working toolkit for people who make commercial decisions: a valuation modeller, a searchable reference desk, and a full curriculum in strategy, valuation and corporate finance.

BUILD AND SAVE VALUATION MODELS
Create a discounted cash flow model on your own numbers. Set forecast drivers year by year, build the cost of capital from CAPM, choose Gordon growth or an exit multiple for terminal value, and walk the equity bridge.

You get a 5×5 sensitivity grid across WACC and the terminal assumption, a value bridge waterfall, a football field against trading and transaction multiples, and the full free cash flow build.

Every model is checked automatically against the tests a reviewer would run by hand: terminal value share, growth versus GDP, capex against depreciation, margin expansion without a mechanism, and cost of capital plausibility.

Export a formatted one-page PDF report, or export the model data to move it between devices.

LOOK IT UP IN SECONDS
190 concepts and formulas — WACC, EV/EBITDA, ROIC, IRR, free cash flow, the cash conversion cycle, Porter's Five Forces, VRIO, network effects and more. Each entry gives the definition, the formula with every variable defined, a worked example, when to use it, and the pitfalls that catch people out.

Search matches abbreviations and synonyms, so "WACC", "cost of capital" and "discount rate" all reach the same entry. Everything is indexed in iOS Spotlight, so you can search from your home screen without opening the app, and Siri can read a definition aloud.

CALCULATE
Ten calculators covering WACC, CAPM, NPV, IRR, terminal value, the enterprise-to-equity bridge, DuPont ROE, break-even, loan payments and CAGR. Each links back to the concept behind it.

LEARN IT PROPERLY
23 tracks and 86 lessons across three domains:

• Strategy — foundations, competitive analysis, positioning and advantage, customer and value, business models and unit economics, growth and M&A, uncertainty and foresight, execution
• Valuation — DCF foundations, cost of capital, multiples and comparables, transactions and special situations
• Corporate finance — financial statements, performance and ratio analysis, capital structure, investment appraisal

Every lesson ends with a scored quiz and a prompt to apply the idea to your own business. Where a framework's evidence is contested, the lesson says so rather than presenting it as settled.

MAKE IT STICK
A daily spaced-repetition review brings concepts back at widening intervals, adapting to how well you know each one.

PRIVATE BY DESIGN
No account. No analytics. No network calls. Everything — your models, progress, notes and review history — stays on your device.

Advent Nexus is a corporate advisory firm. This app is an educational and analytical tool. It is not investment, tax or legal advice.
```

### Keywords (100 char max, comma-separated, no spaces)
```
valuation,dcf,wacc,finance,strategy,ebitda,capm,corporate,cfo,npv,irr,roic,mba,investing,analysis
```

### Category
- Primary: **Finance**
- Secondary: **Education**

> Finance as primary is deliberate. It positions the app against professional
> tools rather than against study-aid apps, which is both more accurate and a
> better answer to 4.2.

### Age rating
**4+** — no objectionable content, no user-generated content shared between
users, no web access.

### Support & marketing URLs
```
Support:  https://adventnexus.com/app/support
Marketing: https://adventnexus.com/app
Privacy:   https://adventnexus.com/app/privacy
```

### App Privacy questionnaire
Answer **"Data Not Collected"** across every category. This is literally true:
the app makes no network requests and contains no analytics SDK.

### Export compliance
Already declared in the project — `ITSAppUsesNonExemptEncryption = NO`. App
Store Connect will not ask.

---

## Reviewer notes (paste into "Notes" on submission)

```
No account or login is required — the app is fully functional on first launch with no sign-in, and there is no server component.

This is a professional analysis tool, not a reading app. To see the primary functionality quickly:

1. Open the "Models" tab and tap "Open the worked example". This creates a fully populated discounted cash flow valuation.
2. In that model, tap "Capital" and change the "Perpetual growth" field. The headline value per share at the top recalculates live, and the automated review notes on the Output tab update to flag the assumption if it exceeds long-run GDP growth.
3. On the Output tab, scroll to see the sensitivity grid, value bridge waterfall, football field chart and the full free cash flow build table.
4. Tap the "..." button top-right and choose "Export one-page report" to generate a formatted PDF via the share sheet.
5. The "Reference" tab has 190 concept entries with formulas and worked examples, plus 10 interactive calculators under the "Calculate" segment.
6. The daily review on the "Today" tab is a spaced-repetition system with per-card scheduling state.

The app also indexes its reference library into Core Spotlight and exposes three App Intents, so definitions are searchable from the iOS home screen and readable by Siri.

All data is stored locally. The app makes no network requests of any kind.

Advent Nexus is a corporate advisory firm; this app is an educational and analytical tool for our clients and is clearly labelled as not constituting investment, tax or legal advice.
```

---

## Screenshots

Required: **6.9" iPhone (1320 × 2868)**. Capture in the Simulator with ⌘S.

Recommended set, in order — lead with the tool, not the content:

| # | Screen | Caption overlay |
|---|---|---|
| 1 | Model editor, Output tab, headline visible | "Build a DCF on your own numbers" |
| 2 | Sensitivity grid + value bridge | "See what actually moves the answer" |
| 3 | Automated review notes | "Every assumption checked automatically" |
| 4 | Reference detail — WACC entry | "190 formulas, defined and worked through" |
| 5 | WACC calculator | "Calculate it without leaving the app" |
| 6 | Learn tab, tracks by domain | "23 tracks. Strategy, valuation, finance." |
| 7 | Daily review card | "Review that makes it stick" |

---

## Privacy policy — minimum viable text

Host at `adventnexus.com/app/privacy`:

```
Privacy Policy — Advent Nexus iPhone App

Last updated: [DATE]

The Advent Nexus app does not collect, transmit or store any personal data on
our servers. The app contains no analytics, no advertising, and makes no
network requests.

Information you enter — your name, learning progress, notes, bookmarks, review
history and valuation models — is stored only in the app's private storage on
your device. It is included in your device backup if you have iCloud Backup or
encrypted local backups enabled, under Apple's terms. We have no access to it.

Deleting the app removes all of this data.

We do not use third-party SDKs, trackers or cookies in the app.

Contact: [EMAIL]
```

---

## Pre-submission checklist

- [ ] Apple Developer Program enrollment complete (Organization, for the
      "Advent Nexus" seller name — needs a D-U-N-S number, start early)
- [ ] Bundle ID `com.adventnexus.strategy` registered
- [ ] Builds and runs clean on a physical device, not only the Simulator
- [ ] Tested at the largest Dynamic Type size — no clipped text
- [ ] Tested in Dark Mode on every tab
- [ ] VoiceOver pass over the Models tab (charts carry accessibility labels)
- [ ] Privacy policy page live at the URL entered in App Store Connect
- [ ] Screenshots captured at 1320 × 2868
- [ ] Reviewer notes pasted
- [ ] Export compliance — already handled in the project
- [ ] Decide listed vs unlisted distribution before submitting
