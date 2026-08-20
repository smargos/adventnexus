# Advent Nexus — Client Learning Desk

A native iPhone app (SwiftUI) that teaches Advent Nexus clients strategy, valuation and
corporate finance, with a searchable reference desk for concepts and formulas.

---

## What's in it

**A valuation workspace · 190-entry reference desk · 10 calculators ·
23 tracks / 86 lessons · spaced-repetition review**

### The valuation workspace

The centrepiece, and the reason this is a tool rather than a reader. Clients
create and save their own DCF models:

- Forecast build — revenue growth and EBITDA margin year by year, D&A, capex,
  working capital against the *change* in revenue, tax
- Cost of capital — CAPM cost of equity, target-weight WACC, live recalculation
- Terminal value — Gordon growth or exit multiple, each showing what the other
  would imply, plus the mid-year convention
- Equity bridge — debt, surplus cash, minorities, other claims, diluted shares
- **Outputs** — 5×5 sensitivity grid across WACC and the terminal assumption,
  value bridge waterfall, football field against trading and transaction
  multiples, and the full free cash flow build table
- **Automated review notes** — the checks a reviewer runs by hand: terminal
  value share, growth versus GDP, capex against depreciation, unexplained margin
  expansion, cost of capital plausibility, negative equity value
- **Export** — a formatted A4 PDF one-pager, or the model data as JSON

Engine (`Workspace/ValuationEngine.swift`) is pure and deterministic — no UI, no
I/O, so it is directly unit-testable.

### Everything else

| Domain | Tracks |
|---|---|
| **Strategy** (15) | Foundations of Strategy · Industry & Competitive Analysis · Positioning & Advantage · Customer & Value · Business Models & Unit Economics · Growth, Portfolio & M&A · Uncertainty & Foresight · Execution & Alignment · **Corporate Strategy** · **Competitive Dynamics** · **Capabilities & Organisation** · **Platforms & Ecosystems** · **Innovation & Technology Strategy** · **Strategic Thinking & Decision Quality** · **Global & Market Entry Strategy** |
| **Valuation** (4) | Valuation Foundations · Cost of Capital · Multiples & Comparables · Transactions & Special Situations |
| **Corporate Finance** (4) | Financial Statements · Performance & Ratio Analysis · Capital Structure & Policy · Investment Appraisal |

Each lesson has sections with formulas and callouts, key takeaways, an "apply it to your
business" prompt, and a scored quiz with explanations.

### Five tabs

1. **Today** — resume where you left off, the daily review queue, progress stats,
   insight of the day, quick-reference shortcuts. Global search across everything.
2. **Learn** — 23 tracks grouped by domain, filterable, with per-track progress.
   86 lessons, each with a scored quiz and an apply-it prompt.
3. **Reference** — the searchable desk in four modes: Topics, A–Z, Formulas and
   Calculate. Every entry has a definition, full explanation, formula with each
   variable defined, worked example, when-to-use, pitfalls, related entries and a
   link into the lesson that teaches it. Search matches abbreviations and
   synonyms, so "WACC", "cost of capital" and "discount rate" all land on the
   same entry. The Calculate mode holds ten interactive calculators.
4. **Models** — the valuation workspace described above.
5. **Progress** — completion by domain, retention stats, daily goal, streak,
   bookmarks, notes.

### Platform integration

- **Core Spotlight** — all 190 reference entries and 86 lessons indexed, so a
  client searching "WACC" from their home screen gets the definition and a tap
  straight into the entry
- **App Intents / Siri** — "Look up a concept", "Start my review", "Open my
  valuations", with a spoken definition and a snippet view
- **Share sheet** — PDF reports and model exports
- **File import** — models move between devices as JSON
- **Haptics** throughout
- **Dynamic Type** — every face is built on a system text style, so the app
  scales to the accessibility sizes
- **Charts** — native Swift Charts, with accessibility labels and values on
  every chart

---

## Building it

The app is complete: all source, content, assets and the Xcode project are in this folder.

**You need a Mac with Xcode 16 or later to compile it.** iOS apps cannot be built on
Windows — an Apple toolchain restriction, not a project one. Copy this folder to a Mac and
open the project; nothing else needs setting up.

```bash
open AdventNexusStrategy.xcodeproj
```

Then select an iPhone simulator and press ⌘R.

On the Mac, if the target shows a signing error: select the **AdventNexusStrategy** target →
**Signing & Capabilities** → pick your Apple ID team. The bundle identifier is
`com.adventnexus.strategy`; change it if it clashes with an existing App Store record.

- Deployment target: **iOS 17.0**
- Portrait iPhone only (`TARGETED_DEVICE_FAMILY = 1`)
- No third-party dependencies — pure SwiftUI + Foundation
- The project uses Xcode 16 file-system-synchronised groups, so new `.swift` files added to
  the `AdventNexusStrategy/` folder are picked up automatically

---

## Branding

**Palette** — consulting-house blues in the McKinsey register, defined once in
`DesignSystem/Theme.swift`:

| Token | Light | Use |
|---|---|---|
| `deepNavy` | `#051C2C` | Primary dark ground, headers |
| `petrol` | `#034B6F` | Secondary blue |
| `electric` | `#2251FF` | Signature accent |
| `cyan` | `#00A9F4` | Data accent |
| `teal` | `#00777A` | Corporate finance domain |
| `paper` | `#F5F7F9` | App background |

Everything resolves through `Brand.*` tokens with light/dark variants, so changing the six
hex values in `Palette` re-skins the entire app. Full dark mode support is built in.

**Logo** — the real Advent Nexus artwork, extracted at full resolution from the master logo
file (`AN/logo-horizontal-light JPEG FOR PRINT v.2.jpg`) and stored as **template images**
(alpha channel only). Rendering as templates means the artwork takes whatever colour it is
given, so the same asset works on the light background, on the navy header gradient, and in
dark mode — no separate light/dark files needed.

| Asset | Source | Used by |
|---|---|---|
| `AppIcon-1024.png` | mark, 1024×1024, navy on white | Home screen icon |
| `LogoMark` | mark, 316×258 transparent | `AdventNexusMark`, `AdventNexusBadge` |
| `LogoHorizontal` | full lockup, 1645×258 transparent | `AdventNexusLogo` |

API in `DesignSystem/LogoView.swift`:

- `AdventNexusMark(tint:)` — the interlocking rings alone
- `AdventNexusLogo(height:tint:showWordmark:)` — full lockup, width follows the logo's own
  proportions
- `AdventNexusBadge(size:)` — rounded-square badge on the brand gradient

The app icon is already in place — nothing to do on the Mac beyond opening and running.

---

## Editing the content

Content is deliberately separated from application code. Nothing in `Views/` needs to change
to revise the curriculum.

```
AdventNexusStrategy/
├── AdventNexusStrategyApp.swift    App entry + navigation routes
├── Models/Models.swift             Track, Lesson, ReferenceEntry, quiz types
├── Content/
│   ├── Track01Foundations.swift    One file per track — edit these
│   ├── …  Track23GlobalStrategy.swift
│   ├── StrategyLibrary.swift       Track index + unified search
│   ├── ReferenceStrategy.swift     Reference entries — strategy
│   ├── ReferenceStrategyAdvanced.swift  Reference entries — advanced strategy
│   ├── ReferenceValuation.swift    Reference entries — valuation
│   ├── ReferenceFinance.swift      Reference entries — corporate finance
│   ├── ReferenceLibrary.swift      Reference index + ranked search
│   └── Insights.swift              Daily rotating insight
├── Workspace/
│   ├── ValuationModel.swift        The saved document type
│   ├── ValuationEngine.swift       Pure DCF engine + diagnostics
│   ├── ModelStore.swift            JSON-file persistence, import/export
│   └── ValuationReport.swift       A4 PDF report renderer
├── Services/
│   ├── SpotlightIndexer.swift      Core Spotlight indexing + routing
│   ├── Shortcuts.swift             App Intents / Siri + deep links
│   └── Haptics.swift
├── DesignSystem/                   Theme, components, logo, formula rendering
├── Store/
│   ├── ProgressStore.swift         Progress, bookmarks, notes, streak, role
│   ├── ReviewScheduler.swift       SM-2 spaced repetition
│   └── Calculators.swift           Pure calculation functions
└── Views/
    ├── Workspace/                  Model list, editor, output, charts
    └── …                           Home, Learn, Reference, Review, Profile
```

**To add a lesson** — add a `Lesson` to the `lessons:` array in the relevant track file.
**To add a reference entry** — append a `ReferenceEntry` to the relevant `Reference*.swift`
file; it appears in search, A–Z, and its category automatically.
**To add a track** — create `Track17….swift` and add it to `StrategyLibrary.tracks`.

Lesson bodies support inline `**bold**` and `*italic*` markdown.

---

## Data and privacy

Progress, bookmarks, notes and review history live in `UserDefaults`. Valuation models are
individual JSON files in Application Support, so they can be exported, backed up and
inspected outside the app. No account, no analytics, no network calls of any kind — nothing
leaves the device.

If Advent Nexus later wants progress synced to a back office, replace `persist()`/`load()`
in `ProgressStore.swift` and `ModelStore.swift` with an API client. Nothing else changes.

## Submitting to the App Store

See [APP_STORE.md](APP_STORE.md) — ready-to-paste metadata, the reviewer notes written
specifically to pre-empt a Guideline 4.2 challenge, screenshot plan, and a privacy policy
template.

---

## Content notes

The curriculum is written from standard frameworks and finance practice: Porter, Rumelt,
Lafley & Martin, Christensen, Kim & Mauborgne, Osterwalder, Barney's VRIO,
Kaplan & Norton, Modigliani–Miller, CAPM and the standard DCF/multiples toolkit. Where a
framework's evidence is genuinely contested — the size premium, disruption theory's
predictive record, the conglomerate discount, blue ocean's retrospective examples — the
lesson says so rather than presenting it as settled.

Benchmark figures (equity risk premium ranges, take rates, leverage norms, control premia)
are typical practitioner ranges and should be refreshed against current market data before
being quoted to a client.
