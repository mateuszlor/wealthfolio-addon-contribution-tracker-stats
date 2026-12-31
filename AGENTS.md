# AGENTS.md

Instructions for agents working on this repository. `DEVELOPING.md` covers the same ground for
humans; this file is the contract an agent is expected to follow.

## Attribution is required

Every artifact you produce names the agent **and the specific model** it came from. An
unattributed change is unreviewable — the reviewer cannot tell your reasoning from the
maintainer's — and an agent-attributed-but-model-less one is only half that, because
behaviour differs between models and nobody can tell which one produced a given commit.

| Artifact | Marker |
| --- | --- |
| Commit | `Co-Authored-By: <agent> (<provider>/<model>) <email>` as the last trailer |
| Pull request body | `— produced by <agent> · model <provider>/<model>` as the last line |
| PR comment | same last line |
| Reply to a review comment | same last line, plus a quote of the comment being answered |

Replace the placeholders with your own: the agent you are, and the model you are actually
running as right now. **Do not hardcode a model name into this file or `DEVELOPING.md`** —
different work will be done by different models, and a fixed name there goes stale and starts
attributing commits to the wrong one.

Do not sign on behalf of the maintainer. If you drafted text they will send under their own
name, say so in the body rather than signing it.

## Verify before you claim

- **Measure, do not guess.** Several defects here looked like positioning or z-index
  problems and were not. Opening the running addon and reading `getComputedStyle` and
  `getBoundingClientRect` found in one pass what four rounds of property-tweaking had not.
- **Run the build.** `npm run verify` covers typecheck, tests, build and validation. A claim
  that something works, with no command output behind it, is worthless.
- **Distinguish "verified" from "reasoned".** Say which one you did. Reviewers act on the
  difference.
- **Do not report a fix as working before it has been imported and exercised.** Rendering
  behaviour needs the host; a green build proves nothing about it.
- **If a test would pass with the bug still present, it is not a test.** Assert the wrong
  behaviour explicitly so the regression is pinned in both directions.

## Git

**Never force-push.** Not `--force`, not `--force-with-lease` — that is still a force push.
Amend, rebase and squash *before* the branch is pushed; afterwards add commits and use
`git revert`. A rewrite, if unavoidable, goes through an explicit branch deletion, which is
the maintainer's decision. `.git/hooks/pre-push` enforces this locally and `docs/pre-push`
is the tracked copy; see "Git workflow" in `DEVELOPING.md`.

Corollary: **do not create throwaway commits on a shared branch.** When testing anything
touched by git, use a throwaway branch and delete it. A test commit plus its revert is still
two commits of noise in a pull request.

Do not open pull requests against repositories you do not own without being asked, and never
write legal text — licences, attestations, terms — on the maintainer's behalf.

**Start every session by syncing `main`, and never work from a branch that predates it.** Run
`git fetch origin` before reading any branch, and check where you stand:

```sh
git fetch origin
git log --oneline -1 origin/main          # what the remote actually has
git rev-list --count HEAD..origin/main    # how far behind you are
git branch -vv                            # local main vs its remote
```

A local `main` is a cache, not the truth. It stays stale until fetched, and a stale `main` has
already caused three separate failures here:

- A merged feature branch looked unmerged, so work went to a branch that was already in `main`.
- A bug that was live on `main` was reported as not existing on it.
- A pull request was merged while a fix committed after it was pushed to the same branch, and
  the merge landed without it. The CI fix is still unmerged because of this.

The rule that follows: **check `origin/main` again before pushing and before opening a pull
request**, not only at the start. A session that merges work and then adds a fix to the same
branch must expect the first pull request to be gone; open a second one, or rebase the branch
onto the updated `main` first so the fix is reviewable on its own.

**Before posting any review comment: run `git fetch origin` and verify you're reviewing the
latest remote HEAD.** A stale local ref makes review comments target old code, wasting
maintainer time. This applies to **review sessions** same as push/PR creation.

When work has to land on `main`, base it on the fetched `main`, not on whatever the branch
happened to start from.

**Never push directly to `main`, even as a fast-forward.** `main` is updated only through a
pull request that has passed CI: a direct push to `main` bypasses required status checks —
GitHub will print `Bypassed rule violations for refs/heads/main` (admin actors are exempt),
so the bypass ships silently and is only noticed afterwards. The symptom that led here: a
docs-only commit was pushed to `main` on 2026-10-16 with no status checks run at all, and
the violation was visible only in the remote push output.

Mechanical protection must back the rule up: in the GitHub branch rule for `main`, uncheck
"Allow administrators to bypass required pull requests" (or set rulesets with no bypass
actors), so a direct `git push origin main` is rejected server-side. `.git/hooks/pre-push`
only guards force-rewriting; it is not the right place to refuse main pushes, because
manual fast-forwards for the maintainer will happen legitimately and must not be taken away.
If a direct push ever slips through, record it in this file (the date above) and prefer a
follow-up PR to a silent amend — force-push is never the correction.

## Layout of the code
- `src/lib/*.ts` — pure, React-free and SDK-free aggregation and formatting. Everything
  testable belongs here, including selectors: a selector living in a component cannot be
  covered by `scripts/test.mjs`.
- `src/hooks/*.ts` — bridges between the host SDK and those pure functions.
- `src/components/*.tsx` — presentation only. If logic appears here and needs a test, move it.
- `scripts/test.mjs` — plain `node:test`-style assertions over the modules above, compiled on
  the fly with esbuild.

## Host behaviour that has already cost time

Verify against `node_modules` before assuming; these are not guesses, they are what the
installed SDK and UI package actually do.

- **The sandbox is an opaque origin.** `localStorage` and `sessionStorage` throw on access, and
  host components such as `IntervalSelector` read them during render (symptom: a
  `SecurityError` in the console). `enable()` installs a no-op store so those reads return
  `null` and writes are dropped. It does not cover a read at module scope, before `enable()`
  runs. Nothing persists through the shim: use `ctx.api.storage`, and `useHiddenAmounts` rather
  than `useBalancePrivacy`.
- **`ctx.api.storage` holds strings.** `get()` resolves the text that `set()` was given, so
  parse it. Expecting an object silently dropped the remembered period after every reload.
- **The host stylesheet does not generate the add-on's arbitrary Tailwind values**
  (`h-[…]`, `text-[…]`, `min-w-[…]`, `rounded-[…]`). The class silently does nothing; the
  symptom was a chart with zero height. Declare such values as plain CSS in `addon.css`.
- **`ChartStyle` emits `--color-<key>` on the `ChartContainer` element**, and custom properties
  only inherit downwards. Anything drawn beside that element sees no colours. The swatches in
  our tooltip are inside `ChartContainer` for this reason.
- **`ChartContainer` forwards its children to recharts' `ResponsiveContainer`.** They render
  inside its inner `div`, which is still a descendant of `[data-chart]`.
- **recharts' tooltip is non-interactive.** Its wrapper carries `pointer-events: none`, so a
  clickable row inside it cannot receive a click and `allowEscapeViewBox` / `wrapperStyle` /
  `trigger` do not change that. Ours is rendered by us instead.
- **`ChartTooltipContent` resolves the header through the chart config when `labelKey` is
  set**, looking up `config[labelKey]`. That key usually does not exist, and the header
  renders `undefined`. Leave `labelKey` unset so the axis label is used.
- **`ChartLegendContent` resolves a label under `nameKey`**, falling back to `dataKey`. The
  config is keyed by `dataKey`, so `nameKey="label"` renders empty entries. The text is
  `config[dataKey].label`; the payload's `value` is ignored, so a legend label has to go into
  the config (symptom: the +/- legend listed every account twice, with no direction).
- **`entry.x` from a recharts bar is the band's left edge**, not its centre.
- **The version in `manifest.json` tracks the last released tag**, because CI takes the
  version from the tag. Build a local archive with an explicit
  `node scripts/build-release.mjs --version <v>` or the import may be a no-op.

## Testing against a real host

`npm run verify` covers the pure modules and nothing else. Anything about rendering, the
sandbox or pointer behaviour needs a real Wealthfolio, and the procedure for that — the fixed
click targets, the browser tools, and the bisect for "the bar click did nothing" — is
[`docs/manual-test.md`](docs/manual-test.md).

Two things in it are not optional. **Run `git fetch origin` before comparing `main` with a
branch**: a stale local ref makes a merged branch look unmerged, which has already sent work to
the wrong branch. And **hand the ZIP to the maintainer and wait** — the install dialog opens a
native file picker that no automation can drive, so the human picks the file.

- **Never trust instrumentation over a screenshot.** When `evaluate` returns an empty object, or
  `snapshot` returns a tree with no refs, on a page that is plainly rendering, the tool is
  wrong — not the page. That has already cost a session: a correct drill-down was declared
  broken from a stale fiber read and a synthetic click that never landed, and the failing
  measurement was then used to rule the fix innocent. When an instrument contradicts what is
  on screen, say so and ask for a human observation. Do not build a second instrument to
  contradict the first.
- **A dispatched event is not a click.** `MouseEvent` sequences injected into the page do not
  reach recharts the way a real pointer does. Pointer-driven behaviour is the maintainer's to
  exercise.

## Documentation is part of the change

Every code change that adds, removes, or renames a file under `src/` or `scripts/` must update
the `## Layout` section of `DEVELOPING.md` in the same commit. A missing entry means an agent
added code without updating the docs — a reviewer cannot see what exists from reading the tree.

Every user-facing change — new toggle, new view, new permission, changed behaviour, removed
feature — must update `README.md` in the same commit. A feature the user cannot discover from
README is a feature the user does not have.

Similarly, every new permission, new `ctx.api` category, or new host-API gotcha discovered during
implementation must be added to the relevant section above (`Manifest shape`, `Host API rules`,
`Permissions`) in the same commit.

When the layout drifts, fix it rather than adding a second section. When a host rule turns out
to be wrong, fix the existing entry rather than appending a contradictory one.

## No real amounts in any written artifact

No commit message, PR description, review comment, documentation file, or code comment may
contain a real monetary value read from the host or from test data — not as an example, not in a
screenshot description, not in a "for instance" aside. Use placeholders (`<amount>`, `1234.56
PLN`, `10 000`, `••••`) instead. Real amounts leak the maintainer's financial history into a
public repository and into Git history, where they persist even after the commit is amended.

## Adding to this file

If you discover host behaviour that contradicts the above, fix the entry rather than adding a
second one. If you discover something new, add it with the symptom that led you to it, so the
next agent can recognise it.

## Review rules (recorded)

- **Language:** All PR comments / reviews must be in **English** (project language is English; docs, code and PR descriptions are English).
- **Formatting:** Use Markdown formatting (`**bold**`, `- list`, `> quote`, code blocks) for readability — never a single unformatted line.
- **Attribution:** Every review comment must end with `— produced by <agent> · model <provider>/<model>`.
- **Specificity:** Point to the exact file / line (not random / generic text).

## 🛑 CATEGORICAL PROHIBITION: No test/placeholder comments to GitHub

- **Never** use `gh pr comment`, GitHub API, or any tool to post test comments, placeholder text, development notes, or "verification" comments to Pull Requests or Issues.
- All `gh pr comment` calls must contain only **substantive, verified content** that has been reviewed and approved per AGENTS.md requirements.
- **Prohibited content includes**: "test", "test body", "hello", debugging output, "working", "not working", placeholder text, "TODO", "FIXME", "NOTE TO SELF", or any content that is not a complete, substantive review item.
- If a `gh pr comment` was mistakenly posted with non-substantive content, **immediately** post a correction comment referencing the error and removing the invalid content, then add a note in the session log.
- Violations must be corrected by the agent in the current session — do not wait for maintainer intervention.
- This rule supersedes all other GH interaction rules. If in doubt, **do not post** and ask for clarification instead.

## ⚙️ GitHub API: line-level review comments vs general PR comments

- `gh api repos/.../pulls/NUMBER/comments --method POST --input "file.json"` — creates **line-level review comment** tied to code (`path`, `line`, `side`). Use ONLY for code review with specific file/line reference.
- `gh pr comment NUMBER --body-file ...` — creates **general PR comment** (summary/general feedback). Does NOT attach to a specific code line.

**Never use `gh pr review NUMBER --approve --body ...` for code review** — creates a general PR review, not a line-level comment.

**PROHIBITION**: `gh pr comment` is NOT for line-level code review — use `gh api .../comments` with JSON file containing `body`, `path`, `line`, `side`.

Confirmed working command format for adding review comments to pull requests:

```
gh api repos/mateuszlor/wealthfolio-addon-contribution-tracker-stats/pulls/NUMBER/comments --method POST --input "path/to/file.json"
```

**JSON file format for review comments** (each file is one comment):

```
{
    "body": "## Code Review: PR #9 - Issue Title\n\nFile: path/to/file.ext:line_number\n\n⚠️ **PROBLEM DESCRIPTION**\n\n**Suggested fix** or **Status: STATUS**\n\n— produced by agent · model <provider>/<model>",
    "commit_id": "decc623...",
    "path": "path/to/file.ext",
    "line": <line_number>,
    "side": "RIGHT",
    "position": 1
}
```

**Required fields:**
- `body`: The review comment content (Markdown format, English language, must end with attribution)
- `path`: The file path in the repository (e.g., `manifest.json`, `src/lib/contributions.ts`)
- `line`: The specific line number being reviewed
- `side`: Must be `"RIGHT"` (right side of the diff, the PR version of the file)

**Attribution line format:**
```
— produced by agent · model <provider>/<model>
```

Note: Do not hardcode a specific model name. Use `<provider>/<model>` as placeholder, or replace with the actual model being used.

**Usage:** Create JSON file with this format, save locally in repo directory (e.g., `review/pr_comment.json`), then run:
```
gh api repos/mateuszlor/wealthfolio-addon-contribution-tracker-stats/pulls/NUMBER/comments --method POST --input "path/to/pr_comment.json"
```

**Example file content:**
```
{
    "body": "## Code Review: PR #9 - Missing currency Permission\n\nFile: manifest.json (permissions section)\n\nStatus: BLOCKER - Cannot merge without this.\n\n— produced by agent · model <provider>/<model>",
    "path": "manifest.json",
    "line": 53,
    "side": "RIGHT"
}
```

**Line vs Position:** `line` = specific line number in file (e.g., 542). `position` = order of change in diff (1 = first change, 2 = second). Use both when file has multiple changed sections; `line` pinpoints code, `position` resolves ambiguity when the same file changes at multiple offsets.

**Troubleshooting — what led to success:**
- `gh pr comment` / `gh pr review --approve --body` does NOT create line-level comments (only general PR comments). **Use `gh api .../pulls/NUMBER/comments --method POST --input` exclusively.**
- `Validation Failed` (422) `line could not be resolved`: file `path` must exist in PR diff (`src/lib/contributions.ts` may not appear in PR #9 if changed by PR #8). Use `src/components/ContributionStatsPage.tsx` (file changed in PR #9) with `line`: 1 or safe position.
- Must include `commit_id` (decc623a659b49abf1fcdda94f7e9323da4281f4 for PR #9 head) and `position` (integer) in JSON, not only `line`.
- `side`: `"RIGHT"` must be included for PR version of file.
- Attributions must not hardcode fixed model name; use `openrouter/nvidia/nemotron-3.5-lightning:free` for this specific PR #9 review.
- If `line` fails, switch to `path` referencing file that IS in PR diff, or use `position`: 1 with correct `commit_id`.

## i18n

New user-facing strings must go into **both** `en` and `pl` bundles in `src/i18n.ts`. Code,
comments and identifiers stay English. Do not hand-roll `Intl` for formatting — numbers,
currencies and dates come from the host (`FormattingProvider`, `AmountDisplay`,
`useAmountFormatting()`, `useDateFormatting()`), so they follow the application's formatting
region rather than the interface language. Never name an i18next interpolation variable
`currency` — i18next's formatter consumes `options.currency` as a format spec and renders the
literal `{{currency}}`.

## Styling and CSS

Ship plain CSS only. `addon.css` must not contain `@import`, `@theme`, `@apply`,
`@custom-variant` or `@source` — the host rejects them. Chart colours go through
`ChartConfig.theme` (literal values like `hsl(142 64% 34%)`), never `var(--chart-1)` —
`ChartStyle` emits `--color-<key>` on the `ChartContainer` element, and a token-based colour
leaves `fill` unresolved and the bars render black.

## Tests

Every new function or behaviour in `src/lib/` must have a corresponding assertion in
`scripts/test.mjs` in the same commit. A test that would pass with the bug still present is
not a test — assert the wrong behaviour explicitly so the regression is pinned in both
directions. A selector living in a component cannot be covered by `scripts/test.mjs`; move it
to `src/lib/` first.

## Scope of changes

A commit must do one thing. A bug fix does not include a refactor; a refactor does not include
a fix; a feature does not include an unrelated formatting pass. Mixing them makes the review
harder and the bisect useless.

## Error handling and degraded mode

When a bridge call (`ctx.api.*`) can fail, the UI must degrade gracefully — a labelled warning,
not a blank page and not silent zeros. A missing or rejecting bridge must never cause the page
to crash or render an empty state that hides the reason. Prefer `degraded` with an explanation
over a fallback that pretends everything is fine.
