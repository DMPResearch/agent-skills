---
name: visual-ui-check
description: Visually verify UI changes with multiple independent vision-capable model families before calling UI work done. Use after any frontend, CSS, layout, motion, theme, or native screen change to capture rendered screenshots across states/themes/viewports, run parallel cross-family visual critics, fix every P0/P1 defect, re-capture, and confirm the UI both works and looks as expected.
---

# Visual UI check (multi-model)

Passing unit tests, typechecks, and code diffs do not prove a UI looks right or
works on screen. Never mark UI work done from code alone, and never grade your
own screenshots alone. Capture the rendered pixels, send them to **at least two
independent vision-capable model families**, fix every real visual defect, and
re-capture until the panel unanimously approves.

Repo rules (`AGENTS.md` / `CLAUDE.md`) and design-system docs win wherever they
add stricter requirements. This skill pairs with `verify-live` (capture matrix)
and `show-proof` (owner report).

## 1. Capture real rendered pixels

Capture from the **real production or staging build** (or real simulator /
emulator build for native), never a mocked story or mental simulation of CSS.

Cover the states the change actually touches:

- **Viewports**: phone (`390x844` or `430x932`) and desktop (`1440x900`); add
  short phone (`390x660`) or tablet (`768x1024`) when layout or chrome shifts.
- **Themes**: **both dark and light mode**. Dark mode exposes contrast, glass
  opacity, and surface-separation bugs that light mode hides.
- **Interactive states**: resting state plus every touched state — open
  popover/menu/dropdown/sheet, active/selected pill or tab, hover/focus,
  mid-scroll under sticky headers/tab bars, and loading/empty/error states.
- **Motion & transitions**: capture before, mid-transition, and settled frames
  (or a short clip) to catch opacity-0 flashes, skeleton flickers, and layout
  jumps.

Capture routes:

- **Web**: `node ~/.agents/skills/verify-live/scripts/capture.mjs` for full
  viewport/theme matrices, or Playwright / T3 Code `preview_*` tools when
  interactive browser capture is in scope.
- **iOS Simulator / Android Emulator**: in T3 Code, use `device_open` +
  `device_screenshot` (never raw `simctl`/`adb` screenshots unless the user
  explicitly asked). Outside T3 Code, `xcrun simctl io <udid> screenshot` or
  `adb exec-out screencap -p`.

Save captures in a timestamped scratch folder outside git (for example
`/Volumes/DevBox/tmp/visual-ui-check/<slug>-<YYYYMMDD-HHMM>/`) with clear
names (`01-phone-dark-menu-open.png`, `02-phone-light-menu-open.png`, etc.).
Keep secrets, tokens, and personal data out of captures.

## 2. Assemble the multi-model critic panel

Run **at least two vision-capable critics from distinct model families** in
parallel, including **at least one family different from the implementer** (and
ideally two different families so the implementer never votes on its own work):

| Implementer family | Default visual critic panel (parallel) |
| --- | --- |
| **Gemini / Antigravity** | **Claude Opus** (`claude-opus-5-5`) + **Codex / GPT** (`gpt-5.4` / `gpt-6-sol`) or **Cursor Grok** (`grok-4.7-high`) |
| **Claude** | **Gemini** (vision) + **Codex / GPT** or **Cursor Grok** |
| **Codex / GPT** | **Claude Opus** + **Gemini** |
| **Cursor / Grok** | **Claude Opus** + **Gemini** (or **Codex / GPT**) |

### Running the panel

- **In T3 Code**: launch each critic in parallel via `delegate_task` (or
  top-level `t3_thread_launch` when the user prefers tracked root threads),
  giving each critic the absolute screenshot paths, the user's goal, and the
  rubric in `critic-prompt.md`.
- **Via CLI**: invoke vision-capable CLIs in parallel (e.g.
  `CLAUDE_CONFIG_DIR=~/.claude-b claude -p --model claude-opus-5-5`,
  `codex exec -i <shot1.png> -i <shot2.png> ...`,
  `cursor-agent -p --mode ask --model grok-4.7-high`). Before using Claude B,
  check headroom in `/Volumes/DevBox/tmp/usage-guard.log` per `cross-review`.
- **Vision proof is mandatory**: every critic MUST open the actual image files
  and include a short `Observed:` summary naming concrete pixels/elements it
  saw in each capture. If a critic cannot open images or only reads code, its
  response is **invalid (`no-verdict`)** — replace it with a vision-capable
  critic.

## 3. What every critic checks

Use the prompt template in [`critic-prompt.md`](./critic-prompt.md). Every
critic evaluates the captures against seven concrete dimensions:

1. **Intent & functional accuracy** — Does the rendered UI actually match what
   the user asked for? Are labels accurate and unambiguous? Are controls
   present, sensible, and free of dead/orphan affordances?
2. **Overlap, clipping & touch targets** — Any overlapping buttons/icons (e.g.
   adjacent chat actions, floating bars covering text), truncated labels,
   clipped corners, or cramped tap targets?
3. **Visual hierarchy & focus** — When a menu, dropdown, popover, or sheet is
   open, does it clearly separate from the background (dimming, elevation, rim)?
   Is the primary CTA unmistakably primary?
4. **Surfaces, glass & theme fidelity** — Does frosted glass visibly blur the
   content behind it instead of looking flat/opaque? Are dark-mode elevations
   distinct (no muddy grey-on-grey) and light-mode surfaces clean?
5. **Contrast & typography** — Are text, icons, badges, and active pills/tabs
   clearly legible in both light and dark modes? Consistent scale, gutter
   alignment, and spacing rhythm?
6. **States & transitions** — No blank/opacity-0 flash, no unexpected skeleton
   loading state, no broken/stretched image, no layout jump.
7. **Real-data & polish** — No raw IDs, stale test data, duplicate actions,
   placeholder text, or unfinished "AI slop" details.

## 4. Severity gate & fix loop

Each critic grades every defect and cites the exact screenshot filename +
screen region:

- **P0** — Broken or unusable: overlapping/unclickable controls, clipped core
  content, illegible text, wrong state/data, blank flash.
- **P1** — Clear visual/UX defect a user notices immediately: weak focus
  separation, opaque glass, muddy contrast, awkward spacing, misleading copy,
  broken hierarchy, dark/light mismatch.
- **P2** — Minor polish suggestion (non-blocking).

Each critic ends with the exact final line:
- `VERDICT: approve` (valid only with **0 P0 and 0 P1**; an approve that lists
  a P0/P1 counts as `needs-changes`), or
- `VERDICT: needs-changes`.

### Loop rules

1. **Unanimous pass**: PASS only when **every critic** returns
   `VERDICT: approve` on the **latest** build's screenshots.
2. **Verify before editing**: inspect every cited P0/P1 on the screenshot
   yourself so you fix real defects and reject hallucinations with evidence.
3. **Re-capture after every fix**: screenshots from before a fix are stale.
   Rebuild, re-capture fresh screenshots of the affected states, and re-run the
   panel with a one-line summary of what changed.
4. **Disagreements**: if critics split on a subjective P1, inspect the cropped
   region yourself. Fix objective defects; escalate genuine taste trade-offs to
   the owner with the screenshot.
5. **Max 2 failed fix rounds on the same defect**: if a visual issue survives
   two fix attempts, stop spinning and show the owner the before/after shots
   plus root cause.

## 5. Report to the owner

Lead with the visual verdict table and show or link the verified captures:

```markdown
| Critic (Model Family) | Images Opened | P0 / P1 | Verdict | Key Notes |
| --- | --- | --- | --- | --- |
| Claude Opus (`claude-opus-5-5`) | 4/4 | 0 / 0 | approve | Glass blur & focus separation clean |
| Codex (`gpt-5.4`) | 4/4 | 0 / 0 | approve | Contrast & touch spacing hold in light/dark |
```

Include:
- The verified screenshot paths (or inline previews where supported) with
  viewport, theme, and state labels.
- Any P0/P1 defects caught and fixed across rounds.
- **What was not visually checked and why** (e.g., physical iPhone, Android,
  reduced motion) — never claim an unchecked surface passed.
