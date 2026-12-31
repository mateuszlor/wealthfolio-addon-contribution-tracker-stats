# Developing the Contribution Stats addon

Audience: developers changing this addon. For what it does and how to install it, see
[README.md](README.md).

Every artifact states who produced it — commits, pull requests and comments alike. See
[Attribution](#attribution).

## Requirements

- Node.js >= 20 (CI covers 20.19 and 22)
- Wealthfolio >= 3.14.1 for running it

## Getting started

```bash
npm ci --legacy-peer-deps     # React 19 is host-provided, so peer ranges disagree
npm run verify                # typecheck -> test -> build -> validate
npm run build && npm run package:no-bump
```

`npm run package:no-bump` produces `release/contribution-tracker-stats-<version>.zip` and
a convenience copy at `contribution-tracker-stats.zip`. Import that copy through
**Settings → Add-ons → Install from File**.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run typecheck` | `tsc --noEmit` over `src` |
| `npm test` | Regression tests for the pure intake and aggregation modules |
| `npm run build` | Vite library build to `dist/addon.js` (ES module) |
| `npm run validate` | Manifest, bundle and package layout checks |
| `npm run verify` | `typecheck` → `test` → `build` → `validate` |
| `npm run package` | Bumps the version, stages, validates and zips |
| `npm run package:no-bump` | Same, keeping the current version |
| `npm run release` | `clean` → `verify` → `package` |
| `npm run clean` | Removes `dist`, `build`, `release`, local zip |
| `npm run version` | Prints the current version |
| `npm run version:check` | Asserts manifest and package versions agree |
| `npm run version:bump` / `:minor` / `:major` | Bumps the version without packaging |

## Attribution

Every artifact names the agent and the specific model it came from. A reviewer has to be able
to tell an agent's reasoning from the maintainer's, and behaviour differs enough between
models that nobody can tell which one produced a given commit without being told.

| Artifact | Marker |
| --- | --- |
| Commit | `Co-Authored-By: <agent> (<provider>/<model>) <email>` as the last trailer |
| Pull request body | `— produced by <agent> · model <provider>/<model>` as the last line |
| PR comment | same last line |
| Reply to a review comment | same last line, quoting the comment it answers |

The placeholders are replaced per artifact with the agent and model that actually produced it.
No model name is fixed in this file, because different work comes from different models and a
hardcoded one would go stale and start attributing commits to the wrong author.

Never sign on the maintainer's behalf. Text drafted for them to send under their own name says
so in the body instead.

Agents work under `AGENTS.md`, which carries the same rule plus the git constraints and the
host behaviours that have already cost time here.

## Git workflow

**Never force-push.** Not `git push --force`, and not `--force-with-lease` either — that is
still a force push, it just checks the remote tip first.

A published branch is the shared record of what was reviewed, released and based on by other
work. A non-fast-forward push silently drops commits that someone may already have pulled,
so history is only ever extended, never rewritten.

Concretely:

- Amend, rebase and squash **before** the branch is pushed, or not at all.
- Once pushed, add follow-up commits. A fix becomes its own commit rather than an amend.
- `git revert` is the way to undo something already pushed.
- If a rewrite is genuinely unavoidable, delete the remote branch first — an explicit,
  separate act — and push again. That is a decision for the maintainer, not a default.
- **Never push directly to `main`, even as a fast-forward.** `main` is updated only
  through a pull request that has passed CI; a direct push bypasses required status checks
  (the remote prints "Bypassed rule violations for refs/heads/main"). The local pre-push hook
  only guards force-rewrites, so the server-side branch rule (no bypass actors) is what
  enforces it. Symptom that led here: a docs-only commit landed on `main` on 2026-10-16
  with no CI run at all.

`.git/hooks/pre-push` enforces this locally: it refuses any ref whose remote tip is not an
ancestor of the local commit. Hooks are not tracked by git, so after a fresh clone reinstall
it:

```sh
cp docs/pre-push .git/hooks/pre-push && chmod +x .git/hooks/pre-push
```

The copy lives in `docs/pre-push` for exactly that reason.

## Layout

```
src/
├── addon.tsx                          enable(): translations, route, sidebar
├── addon.css                          theme contract for the host's components
├── i18n.ts                            en and pl translation bundles
├── components/
│   ├── ContributionStatsPage.tsx      layout, selectors, summary
│   ├── ContributionChart.tsx          ChartContainer + BarChart
│   ├── DrillDownPanel.tsx             drill-down sheet for bar details
│   └── MonthSwitcher.tsx              custom range button + popover + date picker
├── hooks/
│   ├── useContributions.ts            host bridge: activities -> records
│   ├── useHiddenAmounts.ts            privacy flag in ctx.api.storage (sandbox-safe)
│   ├── useAccountScope.ts             account type filtering (investment/cash only)
│   ├── useConvertedRecords.ts         FX conversion to base currency
│   └── usePersistedWindow.ts          interval window persistence
└── lib/
    ├── intake.ts                      raw activities -> contribution records (pure)
    ├── contributions.ts               bucketing, gap filling, summaries (pure)
    ├── chartSeries.ts                  which series and stacks a view draws (pure)
    ├── convert.ts                     FX rate lookup and conversion (pure)
    ├── privacy.ts                     the host's amount mask, for tooltip strings (pure)
    └── window.ts                      interval window logic (pure)

scripts/
├── test.mjs                unit tests (esbuild transpiles the TS on the fly)
├── validate.mjs            manifest + bundle + archive checks
├── version.mjs             get / set / bump / check
├── build-release.mjs       stage, validate, zip, checksum
└── clean.mjs               remove build output
```

The three `lib/` modules are deliberately free of React and of the SDK, which is what makes
them testable. The hooks are the only place that touches `ctx.api`.

### Per-account split

`bucketizeByAccount` returns `accounts` plus a bucket per period, where every bucket holds a
value for **every** account (zero included). That is what lets the chart render a stable
stack: if a period were missing an account key, the segment order would change between
columns.

### Flows: deposits, withdrawals, net, +/-

A `ContributionRecord` carries a `flow` (`'deposits' | 'withdrawals' | 'net' | 'split'` — the
union reuses the view name for the net case) and a **positive** `amount`. The sign is never
stored: `signedAmount(record, flow)` applies it at read time, so no caller can double-negate and
the drill-down can label each row with `+` / `−` straight from `record.flow`.

`summarize` *signs* but does not *filter* — the callers must narrow with `selectFlow` first.
The test `summarize signs withdrawals under the net view only` pins that contract.

**The view is never swapped.** A ledger with nothing on its side of the switch shows an empty
chart with an empty-state message naming that ledger — it does **not** fall back to a side that
has records. An earlier revision resolved this through an `effectiveFlow` fallback, on the
theory that an empty panel is a misleading panel; it was worse than the problem. It relabelled
the hero total, the buckets, the split and the drill-down behind the user's back, so a viewer
who asked for withdrawals was reading deposits. There is no `resolveEffectiveFlow` in the lib and
the test `a ledger with nothing in it stays empty, it is never swapped for another` pins the
contract that replaced it.

The flow switch stays mounted while the user is on the withdrawals ledger, even in a window
that has none. Gating it on `hasWithdrawals` alone meant narrowing the range deleted the control
the user was holding and stranded them on an empty view they could not leave.

Intake reads only `DEPOSIT` and `WITHDRAWAL`. Transfers (`TRANSFER_IN` / `TRANSFER_OUT`) are
counted in `byType` and then skipped in both directions: a move between the user's own accounts
is not new money nor a real outflow, and counting it would doublecount both sides.

Account scoping lives in `hooks/useAccountScope.ts`: `accounts.getAll()` decides which ids are
investment or cash (`SECURITIES`, `CRYPTOCURRENCY`, `CASH`). A credit card is excluded —
spending on it is not a withdrawal from savings. While the accounts bridge has not answered,
the gate stays open so a slow bridge never blanks the page; if it answers, `unknown-account`
rows (activities with no id) are kept **out** of a known scope.

The gate is keyed on `undefined` versus `[]`, and that distinction is load-bearing. `[]` is a
*closed* gate — the host's honest "no investment or cash account" — so a bridge that is
missing, rejecting, or answering with a non-list must resolve to `undefined` and raise
`degraded`, never to `[]`. `loadAccountScope` is the pure seam that decides this and
`accountScopeState` maps the outcome to what the page reads, so `npm test` covers it without a
React renderer. A degraded bridge lets credit-card rows through; the page shows that as a
warning, because an unexplained empty ledger is worse than a labelled one.

Both views share `buildPeriodAxis`, so the total and the split chart lay bars on exactly
the same x-axis. `fillGaps` is a thin wrapper over it for the total view.

Account ordering is by total contribution, then by name. Without the name tiebreak the
legend would shuffle between reloads when two accounts contribute equally. Account names
are normalised in the lib (`readAccount` in `intake.ts`, plus a guard in
`bucketizeByAccount`) rather than at the call sites, because a record that reaches the lib
without an account would otherwise produce a series literally named `undefined`.

The chart component is series-generic: it renders whatever series it is handed and reads the
stack id off each one. Which series exist, and which stack each belongs to, is a view-level
decision — which series and stacks a view draws — made in `src/lib/chartSeries.ts`, not here.
Colours come from `seriesColor(index)`, a literal palette — never from a CSS token, for the
reason described above. Only the topmost segment gets `radius`, otherwise every stacked
segment shows rounded corners mid-column.

Which series a view draws, and which stack each belongs to, is decided in
`src/lib/chartSeries.ts` rather than in the page. It was a `useMemo` inside
`ContributionStatsPage` when the regression shipped, and a view that forgot its `stackId`
drew one narrow bar per account inside the band instead of one stacked column — with no
test able to see it from inside a component. Measured in recharts 3.10.1, not assumed:

- `isStacked` is `'stackId' in item && item.stackId != null && item.dataKey != null`, so `stackId: undefined` is
  **not** the neutral case — it is *not stacked*.
- a bar with no stack id gets its own `sizeList` entry, hence its own `offset` inside the
  band: `(size + barGap) * i`. That is the side-by-side layout.

The consequence is a rule worth keeping: **stacking is stated per series, never inferred
from the number of series or from the `split` flag.** The `+/-` totals view is the one that
deliberately names no stack, because its two bars must stay side by side from the axis;
everything that means to draw one column names one.

### The +/- (split-flow) view

`net` answers *how much* the ledger moved by signing both directions into one total per
period. `split` answers *how* it moved by keeping the two directions apart, so the chart can
draw deposits above the axis and withdrawals below it in the same column.

`bucketizeSplit` is the aggregation, and it is **not** a variant of `bucketize`: a `Bucket`
carries one signed `total`, which is exactly what this view must not do. It returns a
`DirectionBucket { depositsTotal, withdrawalsTotal, net, count }`, where both totals are
**unsigned** — the sign lives in which key the value is under, so `net` is their difference
rather than a third thing that has to stay in sync. `signedAmount` treats `'split'` exactly
like `'net'`, because for anything that needs a single number (the hero, the drill-down total)
the answer is the same net figure.

Two things about the rendering are deliberate:

- **The page negates withdrawals when it builds the rows**, not the chart. recharts draws a
  negative value below the axis, and that is the whole mechanism. The alternative — teaching
  the chart a second stacking direction — is what the earlier stacked-withdrawals bug was.
- **`split` no longer disables the `stackId`.** It never did on purpose in the current
  code: `ContributionChart` reads the id off each series, and `splitTotalView` is what
  leaves it out. The old inference — `stacked = series.length > 1 && !split` — could not
  express two stacks, which is why it was replaced; see *Which series and stacks a view
  draws* above for the measured reason omission is not neutral.

The drill-down resolves which direction a click belongs to from the `dataKey` (`deposits`
or `withdrawals`) and carries it as `direction`, so `selectDrillDownRecords` narrows the
panel to that side. Without it, clicking the green bar would list withdrawals too and
disagree with the bar. `direction` also names the panel's caption.

#### `+/-`, per account

`bucketizeByDirection` returns, per period, **two maps** — `deposits` and `withdrawals`,
each keyed by account id and each zero-filled everywhere the axis has a period. It is not a
variant of `bucketizeByAccount` and cannot be replaced by two calls to it: that function
signs its values by flow, so a second call would overwrite the first rather than add a
second column, and it returns one value per account where this needs two. Both totals stay
**unsigned** — the sign is which key the value is under — so the page negates withdrawals
when it builds the chart rows and the chart never learns what a direction is.

The chart draws two stacks, not one. `ChartSeries.stackId` names the stack a series belongs
to and the page sets it to `'deposits'` and `'withdrawals'` separately; sharing one id
would collapse the downward column onto the upward one and every month would read as
"nothing was withdrawn". `ContributionChart` used to infer stacking from
`series.length > 1 && !split`, which cannot express "two stacks" and silently fell back
to one shared id the moment the +/- view grew a per-account mode. It now reads the id off
each series, and rounds the last segment of *each* stack rather than of the whole series
list.

That was half the fix, and the half that remained was the regression: with the inference
gone, nothing else named a stack, so the plain per-account view (deposits, withdrawals,
net) kept drawing one bar per account inside the band instead of one stacked column.
`chartSeries.perAccountView` is what names the single stack those views share.

Three label fields exist because one proved unable to do the job. `label` is the tooltip
row and must be short — it shares its line with an amount and truncates. `legendLabel`
is the legend entry, which renders at full width with nothing competing for the line.
`group` is a tooltip header, stated once above the rows that share it. The per-account
+/- view sets all three, and the sequence of defects that led there is worth keeping:
`label` alone truncated to *"Obligacje · Withdraw…"*; widening the tooltip did not fix
it; and shortening `label` then produced a legend reading *"IKE Millenium"* twice with no
way to tell which entry was which, which is worse than a long tooltip row. `npm test`
pins all three fields.

`legendLabel` reaches the legend through the chart config (`legendText`), not through the legend
payload, whose `value` `ChartLegendContent` ignores.

## Host API rules worth knowing

These cost real debugging time. `validate.mjs` and `typecheck` now enforce most of them,
but the reasoning is worth keeping.

**Call a bridge method bare: no `.bind()`, and no `.call(receiver, …)` either.** Both make the
host serialise the sandbox `Window` and fail with
`DataCloneError: Failed to execute 'structuredClone' on 'Window': function(){} could not be cloned`,
which surfaces as a rejected promise and a silently empty view rather than as an error. This bit
twice: `.bind()` on `storage.get`, and then `.call(exchangeApi, plan)` on
`exchangeRates.getRatesForDates` — written *because* a comment warned about `bind`, and wrong in
the same way. The shape that works is a plain call on the borrowed reference
(`getRatesForDates(plan)`), which is what `settings.get`, `storage.get` and `activities.getAll`
all do.

**Permission category ids are not runtime API domain names.** `ctx.api.exchangeRates` is the
`currency` category; `ctx.api.alternativeAssets` is `alternative-assets`;
`ctx.api.contributionLimits` is `contribution-limits`. Ten of the twenty-three runtime domains
have no same-named category. A validator that matches one against the other silently warns
("not a known SDK API domain") and then skips the call, so the matching permission is never
required — and the host blocks it at runtime instead. `validate.mjs` keeps an explicit
`RUNTIME_API_ALIASES` table for this; add to it rather than matching by name.

**Do not name an i18next interpolation variable `currency`.** `t('key', { currency })` renders the
literal `{{currency}}` on this host, while a sibling `{{reason}}` in the same string interpolates
correctly — i18next's formatter consumes `options.currency` as a format spec. Measured, not
guessed: the string had one working placeholder and one raw one.

**Named imports are verified by TypeScript, not by a parser.** `npm run typecheck`
resolves `export *` chains, `exports` maps and subpaths exactly, and reports invented
names (`Stack`, `Typography`, `Stat` — none of which exist in `@wealthfolio/ui`) as
`TS2305`. Do not hand-roll a checker for this; the type checker already does it.

**`entry` does not exist.** The entry point is `main`.

**`permissions[].functions` is an array of objects**, `{ name, isDeclared, isDetected }`,
not strings. `permissions[].purpose` is required.

**Routes are declarative.** They live in `contributes.routes`, links in
`contributes.links.<slot>`, and the sidebar icon must be a kebab-case name from
`ADDON_ICON_NAMES`. `contributes.routes[].id` must equal the `id` passed to
`ctx.router.add`.

**Do not call `ctx.sidebar.addItem` when the sidebar entry comes from
`contributes.links.sidebar`.** The host builds navigation from the manifest without
running addon code, so a runtime sidebar item with its own `route` registers a second
target with no matching route, and the host reports
`Addon route '<id>' is not available` while the sidebar entry still appears.

**The runtime route path is the absolute host mount** `/addons/<manifest.id>`. A
`contributes.routes[].path` is *relative* to that mount, and is omitted for the addon
root. Registering `/<manifest.id>` breaks route resolution in the same way.
`validate.mjs` asserts the built bundle registers the right path and rejects the bare form.

**`getAll()` resolves `ActivityDetails`, not `Activity`.** The shapes differ:

| Field | `ActivityDetails` (`getAll`) | `Activity` |
| --- | --- | --- |
| date | `date` | `activityDate` |
| amount | `amount` (string) | `amount` (string) |
| symbol | `assetSymbol` | `symbol` |

Reading `activityDate` from a `getAll()` result silently yields an empty chart. Both
shapes are accepted in `src/lib/intake.ts` and covered by a regression test.

**`ctx.api.settings.get()` needs a permission.** The UI language already comes from
`useAddonTranslation().language`, which normalises regional aliases, so reading settings
for it would request access for nothing.

**`ctx.api.storage` holds strings.** Write JSON and parse it on the way back (`parseSelection`
in `src/lib/window.ts`). Expecting an object from `get()` rejects every stored value without
an error: the symptom was a period selection that never survived a reload.

**The sandbox has no `localStorage`, and no `useBalancePrivacy`.** The add-on runs in an
iframe created with `sandbox="allow-scripts"` (no `allow-same-origin`) from `srcdoc`, so it
has an **opaque origin**: natively, any access to `localStorage` or `sessionStorage` throws a
`SecurityError`, and the host classifies a failed write into its *"this add-on uses browser
storage"* toast. Persist anything through `ctx.api.storage` instead — it is a baseline
category, so it needs no `manifest.permissions` entry. The same opaque origin owns its
storage area, so `storage` events and `window.dispatchEvent` never cross the frame: there is
no way to observe the host's own state from in here.

Host components such as `IntervalSelector` read `localStorage` during render, so `enable()`
(`src/addon.tsx`) replaces a throwing `localStorage` / `sessionStorage` with a no-op store:
reads return `null`, writes are dropped. It is installed only when the access throws, and it
does not cover a read at module scope, before `enable()` runs.

The shim stores nothing, so the built-in privacy helpers stay unusable:

| Helper | Why |
| --- | --- |
| `useBalancePrivacy()` | reads and writes `localStorage`; reads always give `false`, writes are lost |
| `PrivacyAmount` | calls `useBalancePrivacy()` internally, so it tracks the app setting, which this addon cannot see |
| `usePersistentState(key, …)` | `window.localStorage` under the hood — reads find nothing, writes are dropped |

What does work is **`AmountDisplay`**, which takes `isHidden` as a prop instead of reading
global state, and the built-in formatters `useAmountFormatting()` / `useDateFormatting()` /
`FormattingProvider`. The page renders them rather than hand-rolling `Intl`, so separators,
fraction digits and the `••••` mask are the host's. The mask lives in `src/lib/privacy.ts`
only because the chart tooltip is a formatter that must return a string, not a component.

Masking must be a **fixed** string. Replacing just the digits left the group separators and
the compact suffix readable, so a hidden total still said "hundreds of thousands" and the
Y-axis printed `••• mln` — which is why the axis is hidden outright (`hideAxis`) instead of
masked. `npm test` guards the mask against becoming value-dependent again.

**Externalise exactly what the host provides.** `vite.config.ts` lists the externals:
`react`, `react-dom`, `@wealthfolio/addon-sdk`, `@wealthfolio/ui`,
`@wealthfolio/ui/chart` and `recharts`. Bundling `react` would break hooks, because the
host renderer owns the dispatcher.

**The sandbox has no `process`.** `vite.config.ts` defines `process.env.NODE_ENV`, and
`validate.mjs` fails the build if the bundle still references `process.env`.

**Ship plain CSS only.** `addon.css` declares the shadcn custom properties the host's
components style themselves from (`--background`, `--foreground`, `--muted`, …); the
sandbox does not receive the application's stylesheet, so `Card` and `Tabs` render without
them. It must not contain `@import`, `@theme`, `@apply`, `@custom-variant` or `@source`.
In particular, never copy `@wealthfolio/ui/styles.css`: it is an uncompiled Tailwind v4
source file and the host rejects it with *"Addon CSS @import rules are not supported"*.

**Arbitrary Tailwind values do nothing.** The host stylesheet does not generate the add-on's
`h-[…]`, `text-[…]`, `min-w-[…]` or `rounded-[…]` classes, and nothing warns about it: the
symptom was a chart with zero height. Declare those values as plain `cts-*` classes in
`addon.css`.

**Chart colours go through `ChartConfig.theme`, not `var(--chart-1)`.** `ChartStyle`
expands the config into `--color-<key>`, so a token-based colour leaves `fill` unresolved
and the bars render black:

```ts
theme: { light: 'hsl(142 64% 34%)', dark: 'hsl(142 44% 48%)' }
```

**`DateRangeSelector` is not a calendar button.** It renders its own preset pills *and* a
trigger. Combined with `IntervalSelector` that produces two rows of pills, and because
every preset is hidden the trigger can never match one, so it always renders in the
filled "custom range" variant. `CustomRangeButton` composes the same host primitives
instead.

## Manifest shape

```jsonc
{
  "id": "contribution-tracker-stats",
  "name": "Contribution Tracker Stats",
  "version": "1.0.1",
  "main": "dist/addon.js",
  "sdkVersion": "3.14.1",
  "minWealthfolioVersion": "3.14.1",
  "icon": "chart-bar",
  "hostDependencies": {
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "@wealthfolio/addon-sdk": "^3.14.1",
    "@wealthfolio/ui": "^3.14.1",
    "recharts": "^3.7.0"
  },
  "permissions": [
    {
      "category": "activities",
      "purpose": "Reads deposit activities to calculate contribution statistics.",
      "functions": [{ "name": "getAll", "isDeclared": true, "isDetected": true }]
    }
  ],
  "contributes": {
    "routes": [{ "id": "contribution-stats" }],
    "links": {
      "sidebar": [{ "route": "contribution-stats", "label": "Contribution Stats", "icon": "chart-bar", "order": 50 }]
    }
  }
}
```

`storage` is deliberately absent from `permissions`: it is a baseline category.

Runtime wiring that matches it (mirrors the documented reference addon):

```ts
ctx.router.add({
  id: 'contribution-stats',                     // === contributes.routes[0].id
  path: '/addons/contribution-tracker-stats',  // === /addons/<manifest.id>
  component: Route,
});
```

Field-level pitfalls are listed under [Host API rules](#host-api-rules-worth-knowing) above
and enforced by `scripts/validate.mjs`.

## i18n

Translations are registered with `registerTranslations()` inside `enable()` (`src/addon.tsx`)
and read with `useAddonTranslation()`, which also hands out the canonical `language`.
`src/i18n.ts` ships `en` — the host falls back to it for any missing language — and `pl`.

Code, comments and identifiers stay English; every user-facing string comes from a bundle.
New keys go into **both** bundles, otherwise one locale renders the raw key.

Formatting is *not* an i18n concern here: numbers, currencies and dates come from the host
(`FormattingProvider`, `AmountDisplay`, `useAmountFormatting()`, `useDateFormatting()`), so
they follow the application's formatting region rather than the interface language.

## Validation

`scripts/validate.mjs` runs the host's own `validateManifest()` from
`@wealthfolio/addon-sdk`, then adds checks the host cannot express:

- `manifest.main` exists and is non-empty
- every `permissions[].functions[].name` belongs to its declared category
- `contributes.links.*.route` references a declared route id; icons are valid
- the bundle registers `/addons/<manifest.id>` and rejects a bare `/<manifest.id>` mount
- the bundle imports only declared `hostDependencies` (a declared package covers its own
  subpaths)
- the bundle has no `react/jsx-runtime` / `react-dom/client` imports, no `process.env`,
  and a default export for the host to call
- the host packages are installed, so typecheck can verify import names
- every `ctx.api.<category>` reference in `src/**` is declared in `manifest.permissions`,
  with comments stripped and baseline categories exempt. Sources are scanned as well as
  the bundle, because optional chaining (`ctx?.api?.activities`) is compiled down to
  `m.getAll()` and the category name does not survive next to the call
- packaged CSS carries no `@import` or uncompiled Tailwind directive
- version agreement, and the archive contains `manifest.json` at its root with no
  `node_modules`

## Versioning

Locally, every generated ZIP increments the version:

| Command | Effect |
| --- | --- |
| `npm run package` | patch |
| `npm run package:minor` / `:major` | minor / major |
| `npm run package:no-bump` | keep the current version |
| `node scripts/version.mjs set <v>` | set an explicit version |
| `npm run version:check` | assert manifest and package agree |

In CI the **git tag is the source of truth** and nothing has to be mirrored by hand.
`release.yml` derives the version from the pushed tag (`v1.2.3` → `1.2.3`), or
auto-increments on manual dispatch via the `bump` choice, then packages with
`node scripts/build-release.mjs --version <v>`.

`--version` writes the version into the **staged** manifest only, so a tagged build never
mutates the checkout. Both `--version 1.2.3` and `--version=1.2.3` are accepted; an invalid
or missing value aborts the release instead of silently falling back to a bump.

The workflow performs **no git writes** — no commits, no tag pushes. That is deliberate:
an earlier version pushed the version bump to `github.ref_name`, which is the tag ref on a
tag push, and the release failed on `! [rejected] HEAD -> v1.0.0 (already exists)`.

`manifest.json` therefore keeps whatever version the last local `npm run package` wrote.
The released version lives in the tag and in the packaged archive, and
`assertArchiveMatchesVersion()` re-reads the manifest from the built archive to confirm it.

## CI and releases

`ci.yml` runs on every push and pull request:

| Job | What it does |
| --- | --- |
| `verify` | `typecheck` → `test` → `build` → `validate` on Node 20.19 and 22 |
| `package` | Builds and zips the addon as a downloadable artifact |
| `self-check` | Inspects the archive: root `manifest.json`, an `addon.js` entry, no `node_modules`, no sourcemaps |

`release.yml` runs on `v*` tags and manual dispatch, verifies, packages and attaches the
archive to the GitHub release. To publish:

```bash
git tag -a v1.0.1 -m "v1.0.1"
git push origin v1.0.1
```

If the tag already exists remotely, delete it first — tags are immutable and a stale one
will ship the wrong build:

```bash
git push origin :refs/tags/v1.0.1
```

If a local tag points at an older commit than `HEAD`, recreate it before pushing, otherwise
you re-publish a stale build:

```bash
git tag -d v1.0.1 && git tag -a v1.0.1 -m "v1.0.1"
```

## Known limitations of the drill-down

Tracked here rather than in a pull-request comment, so they are not lost when one closes.

- **The drill-down is reachable by pointer only.** Recharts' bars are not focusable, so the
  panel opens from hover and there is no keyboard route into it. The rows carry an
  `aria-label` and focus moves to the panel's close button once it is open, which is as far as
  this goes today.
- **Focus is not returned when the panel closes.** The panel unmounts while its close button
  holds focus, so focus falls back to `<body>` and a keyboard user restarts from the top of the
  page. Returning it to the bar that opened the panel, or to the chart wrapper, is the natural
  fix and would also be where a keyboard user lands once the drill-down itself becomes reachable.
- **The column highlight is measured once per hover.** `plotArea` is read on `onMouseEnter`, so
  a resize while the pointer stays on the bar — a window resize, the sidebar collapsing — leaves
  the highlight in stale coordinates until the pointer leaves and re-enters. Cosmetic.
  Re-measuring from the wrapper's `ResizeObserver`, or storing only the segment geometry and
  deriving `top`/`height` in a layout effect keyed on `hover`, would fix it.

## Testing

`npm test` transpiles the pure modules with esbuild and asserts behaviour with
`node:assert`, so there is no test framework dependency. Coverage is deliberately
concentrated on the parts that fail silently:

- `ActivityDetails` vs `Activity` field names, `activityTypeOverride`, comma decimal
  separators, negative amounts, unparseable dates, non-array payloads
- bucketing by month/day/year, chronological ordering
- the per-account split: grouping, zero-filling every account in every bucket, stable
  ordering, name supplied by a later activity, single-account and empty input, and the
  unknown-account collapse
- the +/- view: `bucketizeSplit` keeping the two directions apart, the unsigned totals,
  the hero being their net, and the drill-down narrowing to the clicked direction
- the +/- view per account: `bucketizeByDirection` zero-filling both maps, the two
  directions never netted inside an account, and the three separate label fields
- interval windows and gap filling, including the bucket ceiling
- the privacy mask: fixed width, no digits, separators or unit suffix, identical for every
  locale and every magnitude
- i18n key parity between `en` and `pl`, so a string added to one bundle alone fails here
- semver bumping

UI behaviour is verified by importing the package into Wealthfolio. That includes the one
thing CI cannot check at all — the sandbox itself: press the eye button, reload the route
(the mask must still be there, and no *"add-on uses browser storage"* toast may appear),
then uninstall and confirm the flag is gone.

[`docs/manual-test.md`](docs/manual-test.md) is the procedure for that pass: the install route,
the fixed click targets in the chart, and how to tell a broken click from a broken test. Two
details worth knowing before starting:

- **Build with an explicit version.** `manifest.json` carries the version of the last released
  tag, so re-installing an unchanged version can be a no-op and leaves the old build under test.
  `node scripts/build-release.mjs --version <v>` with anything above the installed version.
- **The install dialog opens a native file picker.** *Install from File* has no `<input
  type=file>` in the DOM; the ZIP has to be chosen by hand.
