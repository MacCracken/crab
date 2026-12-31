# crab — Roadmap

> Milestone plan through v1.0. State lives in [`state.md`](state.md); this file is the
> **sequencing** — what ships, in what order, against what dependency gates.
>
> ⭐ Starting a slot? Read **[The ladder to 1.0](#the-ladder-to-10--what-ships-next-in-order)** — one
> ordered list of what ships next, **each named by the version it will be cut as**, with what an
> operator can newly do, what blocks it and what closes it. Everything else in this file is the
> reasoning behind those releases.
> `handoff.md` has the current state; [`../../CHANGELOG.md`](../../CHANGELOG.md) has what already
> shipped and why.
>
> ⛔⛔ **A MILESTONE IS WHAT AN OPERATOR CAN NEWLY DO. IT IS NOT A DEFECT LEDGER AND IT IS NOT A
> CHORE LIST.** This file has been both. It carried numbered `#NN` deferral tables — rows for things
> already fixed, rows for things that were never bugs, plus a running "corrections to entries in
> this file" section: changelog material wearing a roadmap's clothes. ⛔ **And gates, automation and
> doc chores were then given VERSION NUMBERS of their own, which is worse** — a release says what
> crab can now do, and "the CI runs more steps" is not that.
> ⇒ **Milestones carry features. [Cross-cutting](#cross-cutting-not-a-milestone--do-these-continuously)
> carries everything else and gets no version.** Fixed defects live in the CHANGELOG, release by
> release, described by what they were rather than by a number.

## The north star

crab is designed against [`Crab File Manager Mockups.dc.html`](../../Crab%20File%20Manager%20Mockups.dc.html)
at the repo root — a design canvas with three directions, each drawn full-screen (1280×768) and small
(420×560). **All three are absorbed on the way to 1.0**; they are not alternatives.

| direction | what it contributes | lands in |
|-----------|--------------------|----------|
| **1a** hairline dual-pane | the shell: list/details, view switcher, sidebar, hairline seams, 28px rows | M2–M4 |
| **1c** dense operator view | density: columns browser, gallery preview, transfer tray, volumes, menu bar | M5–M6 |
| **1b** meaning-first | the **assisted-search surface**: NL query, ranked results, WHY IT MATCHED, dupes | M7–M8 |

### Three decisions that are settled, and shape everything below

1. ⛔ **The compositor owns theming. crab ships no theme switcher and no palette of its own.**
   It reads surface/text/accent from the shared **rupa** tokens through `dh_theme_*` and declares
   only which parts of the UI accent is permitted to tint. The light and dark shells in the canvas
   are two **compositor states**, not two crab settings. Any "add a dark mode toggle" request is out
   of scope by construction — see [ADR 0001](../adr/0001-compositor-owns-theming.md).
   ⭐ **And since 0.12.2 it does.** The desktop says which theme it shows (setu 0.11.0's `SETU_THEME`, `CYL_THEME` in
   cylander), and crab draws in that one, from the first frame on. Until then both only shared rupa's default,
   MUDRA dark. A desktop that does not say leaves crab with that. ⭐ The invariant itself holds: crab names no colour
   (`grep -nE '0x[0-9A-Fa-f]{6}' src/ui.cyr` → 0, against 24 `dh_theme_*` calls).

   matched affordances would exist only in one of them. One result model that list, grid, columns and
   gallery all render. See [ADR 0002](../adr/0002-semantic-find-is-a-mode.md).

3. ⚠ **1b's wireframe is the assisted-search surface specifically** — the query bar, REFINE facets,
   ranked list, WHY IT MATCHED and APPEARS IN panels, the dupes-in-set grouping, and the on-device
   guarantee. It is not the app shell; the shell is 1a's.

### Still open (from the canvas's own "Open questions")

- ✅ **Does the second pane ever leave? — ANSWERED and RATIFIED (v0.7.2).** Yes, below **600 px**,
  where two panes could no longer each show the full column set. ⛔ The threshold is **derived from
  crab's own column rule**, not copied from the canvas's 420 px: a pixel lifted from a mockup is a
  number nobody can re-derive when the font or the column set changes. The rule agrees with the
  drawing without quoting it.
- ✅ **Which accent roles does the compositor hand over? — ANSWERED (rupa 0.1.5, dhancha 0.9.20).**
  `on-accent`, and all four grounds clear the WCAG AA floor. ⚠ **The trap that outlives the answer**:
  on MUDRA dark `on-accent` is the *same value as `bg`*, so "this pane has no on-accent pixels"
  cannot be written as a pixel check — it finds background. `render_test` says so at the call site.
  ⭐ And what the accent may mark is settled too (operator, 2026-12-26): where the keys go, and nothing else. A marked
  file has a bar at its left edge instead. `tests/accent.tcyr` holds every frame to it.
- ⛔ **Open: what does the app do about a layout the canvas never drew?** Every artboard is
  1280×768 or 420×560. crab now runs at both, and at 380×220, and accepts anything up to 4096. The
  small-window ratification answered one case by deriving a rule; the rest of the canvas is still
  two fixed sizes, and the next view (M5's grid) will ask the same question again.

### What the canvas draws and crab does not

Compared 2026-12-31: the canvas rendered in a browser, beside crab's own frames at 1280×768, 420×560 and 380×220. ⚠ Until then
this file said "1a shell is in" and named none of this. The order is the canvas's, not a plan; what is planned is in the ladder.

| the canvas | crab |
|---|---|
| ✅ **the tree sidebar** (1a), 224 px wide | PLACES is a tree of folders, up to 216 px wide |
| ✅ **the toolbar** (1a, 2a): back, forward, up; the path as steps to click; a field to find by name; List · Grid · Columns · Gallery as a switcher; a button for the preview | all of it, in a window of 514 by 234 px or more. *Or meaning* is M8. ⚠ 1c's *Sort* and *Filter* buttons are not there: sorting is `s` |
| ✅ **the end of the path and a button to find with** in a small window (1a, 2a) | in the pane's header |
| **the sidebar of a small window is a drawer** (1a, 420×560): 270 px over a dimmed pane, opened and gone again | it stands beside the pane and takes two fifths of the width |
| **the status line counts** (1a, 1c): "9 items · 2 selected · 35.4 KB", "ext2 · 41.2 GB free" | it says the name, size and date of the row under the cursor |
| **the panes are tabs with their paths** (2a): "~/projects/cyrius 9", "~/media/2026 812", + | the letters A and B, and only where one pane is shown |
| **the preview is half the window** (1c, 2a), with a large picture, owner and volume, and *Copy to B* and *Rename…* under it | a column 153 px wide with a 64×64 picture, NAME, KIND, SIZE, MODIFIED, and for a picture its size, camera and date |
| **a gallery is one large picture over a strip of small ones** (1c) | a grid of small ones |
| **a small picture for a folder, and one for each kind of file** (all) | a folder's name ends in `/` |
| **the driven pane has a line of accent along its top** (1a, 2a) | its whole header is in the accent |
| **the transfers are a list** (1c), each with a bar | one tray for the one that runs |
| *Duplicate*, *Move to trash* (2b's File menu) | neither |
| smart folders, tags, the index, *suggested tags*, *semantically near*, all of 1b | M7 and M8 |

⚠ **Three differences are decisions and not gaps**: one view for both panes (1a draws List beside Grid; `CRAB_RS_VIEW` says why
not), one parent beside the listing and not a chain of columns (the write layer has a source and a destination), and a bar at
the edge of a marked row where the canvas tints it (operator, 2026-12-29).

## v1.0 criteria

- [ ] All three canvas directions absorbed — **most of 1a's shell is in** (M1–M4; its tree sidebar
      and its toolbar since 0.13.0; what is missing is [the comparison](#what-the-canvas-draws-and-crab-does-not)) and **1c density is in**
      (M5–M6; ✅ **columns closed at 0.8.8**, the 🦀 button is **0.9.1**); 1b assisted search is M8.
      ⭐ The order the rest of this lands in is [the ladder to 1.0](#the-ladder-to-10--what-ships-next-in-order).
- [x] Reference coverage ≥ 80 % — **89 %** (2026-09-13; 87 % at 0.7.7). ⚠ It has fallen below the line twice
      mid-milestone and been brought back both times; the roadmap gates it **per release** rather
      than at v1.0, because a criterion checked once gets further away at every cut.
      ⭐ **And it is no longer gated by hand**: `ci.yml` runs `cyrius coverage --min 82`, so a cut
      that drops below the floor fails before anyone has to remember to look. ⚠ The floor was 85
      until 0.10.5: cyrius 6.6.8 made the tool honest (it reads `public fn` and whole files) and the
      unchanged tree read 82 %; with `render_test` in the corpus (`[coverage] programs`) it was
      84 % (347/413), and it is **83 %** (389/466 at 0.12.0, 388/467 with the window on cylander; 83 %, 465/560, at 0.13.0). The two suites enter
      93 % of the same functions (`--exec`). (Verified the gate can fail: `--min 85` exits 1.)
- [ ] `docs/benchmarks.md` captured from a real bench harness. ⚠ **Half done**: `tests/crab.bcyr`
      no longer times `bench_noop` — it measures the sort at the cap, at 256 and at the real iron
      122 — but nothing writes `docs/benchmarks.md` from it.
- [ ] Green on iron, not only QEMU. ⚠ **The last burn was 2026-08-30 against 0.7.0's tree.**
      Everything from 0.7.1 onward — the write layer, the tray, recursion, the menu, the M5 views,
      thumbnails, EXIF and 0.7.7's five defect fixes — has run only on the host and under QEMU.
      Both defects crab has ever shipped were iron-only. ⛔ **Sequencing an iron run is the
      operator's call, not this file's.**
- [ ] CHANGELOG complete from v0.1.0; ADRs written for every ⛔ invariant now living in comments.
      ⚠ The CHANGELOG half is **done** — unbroken from `[0.1.0]`. **Five** ADRs exist; the *Rules
      that outlive their milestone* section below is the shortlist of what still deserves one.
- [x] Security audit pass — ✅ **[`docs/audit/2026-08-31-audit.md`](../audit/2026-08-31-audit.md)**,
      the first. Four findings, ranked by what an attacker gets.
      ⛔ **F1 was the trust-model finding, and it CLOSED in 0.7.6**: the gallery's idle walk covers
      only the visible range plus a row of overscan (`crab_grid_visible`) — *scrolling is consent;
      opening a folder is not.* ⚠ What does not close: crab still runs **~17,700 lines of
      third-party parser** (`chitra` + `sankoch`) in-process on attacker-chosen bytes, with
      no guard pages. The per-image budget bounds memory and the visible range bounds reach;
      neither bounds what one crafted visible file can do.
      ⛔⛔ **One finding in the first draft was WRONG and is kept with its correction** — it claimed
      an unbounded read `crab_batch_name` cannot perform. Caught by planting the mutation the finding
      implied and watching the suite stay green, then disproved empirically with a poison tail.
      *An audit that reports a bug which is not there spends the reader's trust.*
      ⚠ Re-run it when the trust model moves again — a new parser, a new dependency, or a view that
      widens what gets read.
- [ ] `docs/examples/` populated — still empty (`.gitkeep` only, checked 2026-09-13).

---

## Milestones

### Shipped — M1 through M6 (v0.5.0 … v0.8.8)

> ⚠ **COLLAPSED TWICE, FOR THE SAME REASON.** M1–M4 were once 516 of this file's 763 lines, and
> M5–M6 were 140 of its 631 — shipped-feature narrative, some of it still carrying `(unreleased)`
> labels that outlived their own tags. **A milestone that shipped belongs in the CHANGELOG, and its
> reasoning belongs in the source comment beside the code it explains.** What a collapse keeps is
> what is NOT done (below) and the lessons that still govern (*Cross-cutting*). **This file is the
> sequencing.**

| milestone | version | what shipped |
|---|---|---|
| **M1** Hardening | 0.5.0 | the P-1 sweep: bounded path helpers, an event loop that does not end itself, a size ladder that cannot overflow; `src/path.cyr` extracted so the suite can reach it |
| **M1.5** The allocation gate | 0.6.0 | **a rendered frame costs the global heap ZERO bytes** (746,440 → 0, across dhancha 0.9.13–0.9.15); `src/app.cyr` extracted from `main.cyr`, which ends in `_entry()` and so could never be tested |
| **M2** The window is real | 0.6.1 | resize, pointer (click, click-to-focus, double-click), the wheel, held-key repeat, `SETU_SURF_FULL_KEYS` |
| **M3** A browser you would use | 0.7.0 – 0.7.1 | sorting, selection memory, argv start paths, deferred statting, real columns, directories past the cap (`#101 readdir_at`), the readable selection (`on-accent`) — ⚠ four items at 0.7.0; real columns, the cap and `on-accent` closed their upstream gates at **0.7.1** |
| **M4** File operations | 0.7.1 – 0.7.5, **0.8.7** | copy · move · delete · open · **mkdir · rename**; empty-pane states; the small-window ratification; drag between panes; the transfer tray with rate and ETA; multi-select; **recursive copy and delete**; the context menu; the batch-rename sheet — and at **0.8.7** the **overwrite policy** (ask per collision, with an `all` arm) that the write layer had shipped without |
| **M5** Views | 0.7.6, **0.8.8** | the preview column with real metadata · header-only image dimensions (no decoder) · **thumbnails** (chitra) · EXIF camera + shot · the **GRID** and **GALLERY** views · the `crab_render` parameter cleanup — and every finding of the first security audit closed. At **0.8.8** the **COLUMNS** view (a view mode of one pane, not N miller panes — the write layer's 0/1 is why) and the **one reader for the 9 px advance** that proportional text will need |
| **M6** Sidebar, volumes, density | 0.8.0 – 0.8.6 | the PLACES sidebar (`b`) and its keyboard route · sidebar **VOLUMES** with capacity bars (agnos `mountlist`#104) · the **menu bar** (`F10`) with `File · Edit · Go · View` and its fit rules · the A/B view switcher · 🦀 Bueller's idle line · pane-header focus · the **pointer routes** (right-click menu, popup pick/dismiss, bar and switcher clicks) · the sidebar's *you are here* marker |

⚠ **M4 rode four PATCH numbers by operator ruling** (0.7.1 – 0.7.5), M5 landed inside `[0.7.6]`, and
M6 spread across `0.8.0 – 0.8.6` — none of them took the `v0.9.x` this file once reserved.
**The milestone→version mapping has now been wrong four times. Re-derive the number at each cut**;
do not trust a heading. ⛔ **And both closed LATE, out of milestone order** — M4's overwrite policy at
0.8.7 and M5's columns at 0.8.8, after all of M6 had shipped. ⇒ *A milestone is a grouping of
features, not a window in time*, which is exactly why the ladder below is ordered by **release** and
not by milestone.

#### What is left of the shipped milestones

Everything else in M1–M6 is done. These are the survivors, each with its reason:

- ✅ **Columns (miller) view — CLOSED (0.8.8).** ⛔ **Never a dhancha gate**; it was gated on
  **crab's own two-pane model**, and the answer was to stop trying to make it a pane arrangement:
  COLUMNS is a **view mode of ONE pane** — the active listing plus a narrow CONTEXT column showing
  the parent with the current directory marked. ⛔⛔ **That is a safety decision, not a layout one.**
  N independently navigable miller panes make `active_pane` something other than a 0/1, and
  `active_pane` is a 0/1 that the entire M4 **write layer** resolves every copy, move and delete
  against: a drag from column k into column k+1 would plan a move of a directory **into its
  own subtree**. K = 2 with one driven column answers that by construction. ⇒ If miller ever goes
  N-deep, **the gate is the write layer, not the renderer**.
  ⭐ Proven on QEMU (`crab-columns-test.py`) — the listing itself is inside the agnos `#ifdef` and no
  host test can reach it.
- ✅ **Proportional text — CLOSED (0.9.0).** crab draws in **Liberation Sans**, read from the kernel's
  own `/fonts/default.ttf`, and the `~` marker finally measures instead of counting.
  ⛔⛆ **The coincidence worth knowing before anyone "verifies" this**: Liberation Sans's `n` is
  1139/2048 em, which at 16 px rounds to **exactly kashi's 9** — so every derived column width comes
  out numerically identical to the bitmap face's. A check that asserted "the advance changed" would
  fail against a working face. The proof is `i=4 m=13`: *the columns did not move; what goes in them
  did.* What follows is the record of how it was carried before it closed.
- **Proportional text** — M5's other, and **half of the crab side closed in 0.8.8**. ⭐ The upstream
  half closed 2026-09-02 (rekha 0.3.6's `rekha_advance_width`, dhancha 0.9.27's `dh_text_advance`).
  ⭐ **0.8.8 gave the 9 ONE reader**: `crab_char_w()` answers `CRAB_COL_CHARW` for the bitmap font and
  the FONT's own advance for anything else, `crab_text_w()` **measures** a string rather than pricing
  it at `length × advance`, and every divide now goes through them. crab still passes `font = 0`, so
  it renders identically — which is exactly why that change was made on its own.
  ⛔ **What is left is the face itself**, and it is load-bearing correctness rather than cosmetics:
  `crab_col_chars` decides how many characters a NAME column holds, which drives the `~` truncation
  rule that exists so two different files never render as one identical row. Under a proportional
  face `px / advance` over-reports and the marker stops being honest.
  ⚠ `CRAB_COL_NAME_MIN`, `CRAB_COL_SIZE_W`, `CRAB_COL_MTIME_W`, `CRAB_PV_W`, `CRAB_GRID_CELL_W` and
  `CRAB_GAL_CELL_W` all encode character counts at 9 px, and they pick the **wrong layout** rather
  than failing honestly. ⚠ It also invalidated the caret arithmetic (`dh_draw_widget_ink` advanced a
  fixed 9 px) — and the scalable path was Latin-1 only (`load8(text + i)`) until dhancha 0.10.4
  decoded UTF-8, which crab's measure followed at 0.10.3.
- ✅ **The door — CLOSED (0.9.1); the 🦀 GLYPH is not.** A mark in the status line opens the menu
  row, so `F10` is no longer the only way in — and for seven releases it was no way at all, because
  aethersafha claimed that key until 0.16.25. ⛔ It costs **zero rows**: the status line became a
  `BOX_H` of [door][text], the shape `crab_pane` already uses for the A/B strip. It uses **no font**
  — three filled boxes — so it needs no character both faces carry (kashi's page is CP437, and it
  has no crab).
  ⛔⛆ **AND THE GLYPH IS STILL CLOSED — this bullet said proportional text would open it, and 0.9.0
  shipped proportional text.** That was wrong: `rekha_char_to_glyph` returns 0 above U+FFFF and the
  face has no format-12 cmap — either alone is enough. (A third wall, the draw walking one byte per
  glyph, fell with dhancha 0.10.4; a four-byte 🦀 reaches the cmap now and the cmap has nothing.)
  ⭐ **CANVAS is the open road** — crab already draws thumbnails through `dh_canvas_new`, and an
  icon is a glyph with no font.
- **Three key spaces, four repos, and crab reads raw wire numbers.** aethersafha forwards
  `bhumi_key_usage(ev)` — an **HID usage** — unchanged. dhancha's `DhKey` constants are puka's
  **ASCII/Unicode sym** space, not evdev (`dhancha/src/event.cyr:61-62`; the word *evdev* appears
  nowhere in dhancha). cylander gives every key both numbers, HID and evdev; crab reads the HID one.
  crab is correct **because it never calls `dh_dispatch`**; anything that
  starts to would inherit the mismatch. ⇒ **Fix it in one place or document it in three.**
  ⚠ This bullet said "dhancha's constants are evdev" for four releases; they never were.

### The ladder to 1.0 — what ships next, in order

> ⛔⛆ **THIS SECTION EXISTS BECAUSE "WHAT IS NEXT" KEPT BEING A READING EXERCISE.** The remaining work
> was spread across *What is left of the shipped milestones*, *Absent affordances*, *Recorded as
> facts*, M7, M8 and the gate table — every item correct, none of them in an order, so each slot
> began by re-deriving the sequence from six places. ⇒ **One ordered list, and every entry is a
> VERSION** — named by what an operator can newly do when that version is cut.
>
> ⛔⛔ **THE ORDER IS THE COMMITMENT. THE NUMBER IS NOT.** This file has mapped milestones onto
> versions wrong **four times** — M4 rode four patch numbers, M5 landed inside one, M6 spread across
> seven, and the `v0.9.x` / `v0.10.0` these sections once reserved never happened. The numbers below
> are the *intended shape*, not a promise: **re-derive the number at the cut** from what the release
> actually contains. What does not move is the sequence and the reason each release sits where it does.
>
> ⚠ **Nothing in [Cross-cutting](#cross-cutting-not-a-milestone--do-these-continuously) appears
> here**, by the rule at the top of this file: gates, automation, lint policy and doc currency are
> how crab keeps working, not what crab ships. They ride along with whichever release is in flight.

> ⚠ **CALL THEM BY THEIR VERSION.** The left column is a reading aid for the dependency notes below
> the table and nothing else — `0.9.0` is the name of the next face, not "rung 2". A number an
> operator can put against a release is the only identifier worth using in a report.

| | version | what an operator can newly do | blocked by | cut it when |
|---|---|---|---|---|
| ✅ | **0.8.8 · Columns** | press `g` to a fourth view: the listing plus a context column naming where it sits | — | **shipped** |
| ✅ | **0.8.9 · Shift** | type a **capital letter** into a name — and `#` and `*`, the batch sheet's own two operators, into the field that advertises them | — | **shipped** |
| ✅ | **0.8.10 · Ready for a face** | *(nothing visible — it is the half of 0.9.0 that is not blocked)* every width crab computes is **derived from the font** instead of from kashi's 9 px, and the suite proves it against a synthetic **proportional** face | — | **shipped** |
| ✅ | **0.9.0 · A real face** | **read crab in a proportional font** — Liberation Sans, from the kernel's own `/fonts/default.ttf` | — | **shipped** |
| ✅ | **0.9.1 · The door** | **open the menu row with the pointer** — a mark in the status line, so `F10` is not the only way in | — | **shipped** ⚠ *not a crab GLYPH — that is closed at three independent levels; see below* |
| ✅ | **0.9.2 · `Go`** | **jump to a place from the menu bar** — every sidebar destination, picked through one navigator | — | **shipped** ⭐ *and it closed a key leak worse than the one recorded* |
| ✅ | **0.9.3 · Symlinks** | **see that a link is a link** — marked `@`, KIND says Link — and know what each verb does with one | — | **shipped** ([ADR 0004](../adr/0004-symlinks-are-shown-preserved-and-dereferenced-on-copy.md)) |
| ✅ | **0.9.4 · A preview that costs nothing** | arrow through a directory of large JPEGs without paying per entry — and see the picture of the file you are actually on | — | **shipped** ⛔ *and it found TWO live wrong-on-screen defects: the thumbnail lagged one file behind, and CAMERA persisted onto text files* |
| ✅ | **0.9.5 · Pointer polish** | **mark a row with the middle button**, and see a popup's highlight follow the pointer | — | **shipped** ⛔ *and the premise was wrong: middle had DISMISSED popups since 0.8.5, in three doc sites' teeth* |
| ✅ | **the daimon decision** | *(not a release — a ruling)* | — | **RULED 2026-09-14: DECLARED.** `cyrius.cyml` carries `[deps.daimon]` (2.6.0 as of 0.12.0, `modules = []`). ⛔ Declared, NOT linked — daimon is a binary with no `dist/`; crab reaches it over its HTTP API. ⛔ **Necessary, not sufficient**: M7 and M8 waited on a daimon surface for files; 2.5.4 / 2.5.5 added it, and other gates stand — see the next row. |
| ◐ | **0.10.0 · The index** (M7) | ⭐ **find duplicates** (`Shift+D`, marks all but the newest) — tags and smart folders still to come | ✅ daimon builds for agnos (2.6.0, re-derived 2026-12-26) · ⭐ **daimon 2.5.4's `/v1/files` holds the index, tags, ratings and smart folders** · ⛔ still: nothing in agnos starts daimon with `--index-root`; no caller auth until daimon 2.7.x; no HTTP client in crab | the index is local, background, battery-aware, and the four smart folders are real |
| ✅ | **0.10.2 · The 6.6.6 stack** | *(a pin release)* nothing new to do — the same crab on cyrius 6.6.6, sadish 0.11.2, rekha 0.9.0, kashi 1.0.10, dhancha 0.10.4, daimon 2.1.4; a `—` in a notice is one dash now (dhancha 0.10.4) | — | **shipped** ⚠ *+49 % binary, measured and pulled apart; DCE is the operator's call* |
| ✅ | **0.10.4 · daimon 2.4.3** | *(a pin release)* nothing new to do — the declared daimon moves to the release that builds and runs on agnos, and no byte of crab moves | — | **shipped** ⛔⛆ *and re-deriving the gate found the eighth false gate: the agnos build was never M7's only one* |
| ✅ | **0.10.5 · The 6.6.20 stack** | *(a pin release)* nothing new to do — the same crab on cyrius 6.6.20 with every dep on the tag its repo cut for it; a `…`, U+FFFD or `⌂` in a name draws its glyph (dhancha 0.10.5 takes kashi's map) | — | **shipped** ⭐ *−86 / −94 KB, 88,576 B of it kashi 1.1.1; every `path` dormant; the daimon tag verified by `cyrius deps`* |
| ✅ | **0.11.0 · The 6.7.9 stack** | *(a pin release — cut as 0.11.0 on operator direction, which moved Assisted search to 0.12.0)* nothing new to do — the same crab on cyrius 6.7.9, the language minor, with every dep on its 6.7.9 tag | — | **shipped** ⭐ *−144 / −142 KB, all but 64 B of it chitra 1.1.0's `sankoch-zlib` profile; seven of eight dep moves changed no byte; CI's lock guard is `cyrius deps --locked`* |
| ✅ | **0.11.1 · The 6.7.18 stack** | *(a pin release)* nothing new to do — the same crab on cyrius 6.7.18 with every dep on its latest tag, each that repo's cut for 6.7.18 | — | **shipped** ⭐ *+8 / +13 KB, all of it rekha 1.1.2's audit; a PNG decode costs ~2.2x its RGBA, not ~2.9x (chitra 1.3.1); CI fails a lock that keeps a superseded pin* |
| ✅ | **0.11.2 · The P(-1)** | *(a hardening release)* a cancel only removes what it was writing; a prompt the listing changed under is withdrawn; a refused transfer leaves the running one alone | — | **shipped** ⭐ *11 HIGH, 21 MEDIUM, 31 LOW, 53 mutants; one frame flag replaces seven publish blocks; see `docs/audit/2026-11-08-0.11.2-p-1.md`* |
| ✅ | **0.11.3 · dhancha 0.12.0** | *(a pin release)* on a real face a long name stops at its column instead of running over Size and Modified, and dragging a window's edge no longer costs memory for every size it passes through | — | **shipped** ⭐ *a name's overrun on Liberation Sans 69 pixel columns → 0; a 500-size drag 684 MB → 6.7 MB, in dhancha 0.12.0* |
| ✅ | **0.11.4 · Whole names** | *(a repair)* a name of up to 255 bytes lists, opens, renames, deletes, copies and moves as itself; a delete aimed at a long name no longer removes a sibling named its first 62 bytes | — | **shipped** ⭐ *the same keystrokes under QEMU: 0.11.3 deleted the sibling, 0.11.4 deletes the file; about +1.0 MB of heap at full use* |
| ✅ | **0.12.0 · Whole names in folders** | copy or delete a folder whose tree holds names of up to 255 bytes; browse pictures without running out of them; ask the program its version with `--version` | — | **shipped** ⭐ *agnos 1.57.18 lets a directory be repositioned, chitra 1.4 decodes in memory crab can give back; on cyrius 6.7.24* |
| ✅ | **0.12.1 · One window library** | *(a repair)* a window larger than the system has a buffer for shows a smaller picture and not the old one; Shift and a held arrow key are let go of when another window takes the keyboard | — | **shipped** ⭐ *the window is cylander's, as in puka, jalwa and thoth* |
| ✅ | **0.12.2 · The desktop's colours** | *(a repair)* crab is in the desktop's theme; a marked file has a bar at its left and is seen under the cursor; the accent is on what the next key goes to, a question included | — | **shipped** ⭐ *every frame held to it: 708 assertions on the pixels, in four themes* |
| ✅ | **0.10.3 · Names measured by character** | **see a non-ASCII name cut where it should be** — `Über.txt` fits an eight-cell column unmarked, `—` is one cell, and a cut never strands half a character before the `~` | — | **shipped** ⭐ *one reader (`crab_char_adv` = `dh_text_decode` + the draw's per-arm advance) for both loops; the fixture face grew a mapped `Ü` because an all-`.notdef` face could not tell the scalar from its lead byte* · ⭐ *and the release ships under `CYRIUS_DCE=1` — 878,376 B on the target* |
| ✅ | **0.13.0 · The tree and the toolbar** | **open the folders of a place in the sidebar** and see there where the pane is; **go back and forward**; press a step of the path; **find a file by its name** below a folder; choose a view with the mouse | — | **shipped** ⭐ *what 1a drew and this file had struck out: dhancha 0.16.0's TREE, and ADR 0002's mode with names for a source* |
| | **0.14.0 · Assisted search** (M8) | ask in words and get ranked results that say **why** they matched | ⭐ **daimon ranks files and says why** — by words, and since 2.5.6 by meaning when it is given a word-vector table; ⛔ no such table ships with agnos · ⛔ and every M7 gate above | the query bar, the MATCH column, WHY IT MATCHED / APPEARS IN, dupes-in-set, and `SAVE AS → Smart folder…` |
| ✅ | **0.9.6 · A drag cannot outlive its listing** | *(a fix release)* drag without a drop moving a file a prompt was asking about | — | **shipped** ⛔⛔ *two data-loss defects: no modal gate on the drop, and a row index that outlived its listing* |
| ✅ | **0.9.7 · H1** | *(a fix release)* cancel a merged copy without losing the folder it merged into | — | **shipped** ⛔⛔⛔ *the oldest confirmed data-loss defect; MEASURED on iron both ways (0/3 → 3/3)* |
| 🏁 | **1.0.0** | — | every box in [v1.0 criteria](#v10-criteria) | see below |

⭐⭐ **0.9.x IS COMPLETE AND ALL THREE KNOWN DATA-LOSS DEFECTS ARE CLOSED** — H1 (0.9.7) and the two
drag defects (0.9.6), each measured on iron both ways. What remains before 1.0 is **0.10.0's
second half, then 0.14.0**. Both waited on **a daimon surface for files**, filed 2026-09-23, and
daimon 2.5.4 – 2.5.6 added it. ⛔⛆ The ruling (2026-09-14) and
daimon's agnos build (2.1.7; verified at 2.4.3, 2.4.4, 2.5.0, 2.5.5 and 2.6.0) were each recorded here as the
last gate in turn; each was necessary and neither was the surface. ⛔ **And the surface is not the last
gate either**: nothing in agnos starts daimon with `--index-root`, its API has no caller auth until
2.7.x, and crab has no HTTP client — see M7.

### ✅ What blocked `0.9.0 · A real face`, and how both cleared in a day

Found by 0.8.10 asking where a face would come from **before** writing the code that loads one. Both
were real, both were filed in the repo that owned the fix, and **both closed within 24 hours**. Kept
as the record, because the pattern is the point: *state the need, decline to approximate it, and let
the owning repo choose the mechanism.*

1. ✅ **THERE WAS NO TRUETYPE FACE IN THE STACK — CLOSED by agnos 1.57.2 + rekha 0.3.8.** A search
   across nineteen first-party repos returned zero `*.ttf`; the `agnos` repo contained no occurrence
   of "ttf", "truetype" or "sfnt" anywhere. ⭐ **The operator's ruling** — *"rekha is that thing...
   but has yet to get Kernel support"* — named the answer, and agnos shipped it the same day as a
   **kernel-owned `/fonts` namespace**: the face embedded kashi-style, assembled at boot into a 2 MB
   direct-map region and **verified by FNV-1a-64 against the generator's hash** before it is exposed.
   **Liberation Sans Regular 2.1.5, unmodified, 410,820 bytes, SIL OFL 1.1** — ⚠ the licence text must
   travel with any redistribution.
   ⇒ **`/fonts/default.ttf`** is the stable contract; `/fonts/LiberationSans-Regular.ttf` is the same
   bytes under the provenance name. Read-only, a `VFS_MEMFILE` fd, ⛔ **`lseek` is -1 — read it
   front-to-back in one pass**. Contract: `agnos-userland-abi.md` §3.5.
   ⭐⭐ **THE FILING'S POSTURE IS WHY THIS IS THE RIGHT MECHANISM AND NOT A STAGED FILE.** It stated
   the need in one sentence and explicitly declined to design agnos's answer, citing VOLUMES. agnos
   then chose something the filing had not imagined and would not have asked for.
2. ✅ **dhancha's SCALABLE PATH ALLOCATED PER CALL — CLOSED by dhancha 0.10.0.** Three moves:
   **sadish 0.5.5** put every per-call `alloc(` behind an `sd_alloc` / `sd_alloc_set` hook and added
   `sd_canvas_blit_at`; **rekha 0.3.10** draws its outline scratch from the same seam; **dhancha
   0.10.0** installs `dh_falloc` as that hook for one `dh_draw_text_ink` and sizes the canvas to
   clip ∩ surface ∩ run rather than to the surface.
   ⭐ **crab's expiry assertion fired exactly as written and is now inverted**: a warm frame under a
   real face costs the global heap **exactly 0**. ⚠ And dhancha's hand-off **predicted crab's failure
   by name and to the byte** from measurements taken against crab 0.8.10 — not `scost > 0` but
   `arena_capacity_total(farena) == cap0`, *got 468,040, expected 16,384*. That is what a filing with
   a gate behind it buys.

⛔ **Three things crab must honour when it loads the face**, all of them from dhancha's hand-off and
all already reflected in the suite: pin **sadish >= 0.5.5** and **rekha >= 0.3.10** (without them the
build is REFUSED — `sd_alloc_set` and `sd_canvas_blit_at` are undefined); render **one warm-up face
frame** at the widest run before measuring, because a cold one chains ~452 KB of arena chunks (the
arena growing, not a leak); and open the face **outside** a draw, since `rekha_font_open` follows the
scoped hook and would die at the arena's first reset.

### M7 — The index

⚠ **0.10.0 on the ladder above** — its first half (duplicates) shipped; the rest waited on a daimon
surface, which daimon 2.5.4 added. The `v0.10.0` this section once reserved is not a promise — M5 landed inside a patch and M6
across seven. Re-derive the number at the cut; it is the operator's.

- ◐ **Local index — daimon's side EXISTS since 2.5.4; three gates stand.** `Local · 41,208 files`,
  `index fresh`, background indexing that `pauses on battery`. ✅ **daimon builds for agnos**
  — re-derived for 2.6.0 on 2026-12-26 (`--agnos` from its tag, 0 errors) — and its own CI runs it
  there. ⭐ `/v1/files` (daimon ADR-010) is the filing's
  items 1–4: an index of the files under the operator's roots, its state (`none` / `building` /
  `catching_up` / `paused` / `fresh`, with progress), a re-walk for a path or everything, surviving a
  restart; built on daimon's loop in slices. ⛔ **What still stands:**
  - **nothing on agnos runs it.** It is off unless daimon is started with `serve --index-root DIR`, and
    nothing in agnos starts daimon that way — only its smoke scripts start daimon at all (`git grep`
    over agnos, 2026-12-26);
  - **no caller authentication until daimon 2.7.x** — anything local can read what the index holds,
    and reading contents is a second opt-in (`--index-content`);
  - **no client in crab** — it vendors no `net` leaf; an HTTP client to 127.0.0.1:8090 is the first
    crab-side step.

  ⚠ **Battery, on agnos**: since 1.57.18 the kernel says when a machine declares no battery, and daimon
  2.6.0 reads that as mains. A machine that may have one still reads as `unknown`, and a walk runs
  there, so *pauses on battery* is not kept on such a machine.
  The filing, closed at daimon 2.5.6: `daimon/docs/development/issues/archive/2026-09-23-crab-needs-a-file-index-tags-and-ranked-search.md`.
  ⚠ crab will not fake an index it cannot back, and will not build its own: *crab reads the shared
  index; it does not silo its own.*
- ◐ **Tags — daimon's side exists (2.5.4).** Manual and suggested (`SUGGESTED TAGS · src → + toolchain
  + cyrius + wip`): tags and ratings per file, batched up to 256 paths, with counts and suggestions
  drawn from a folder's files, kept in a journal that survives a restart. ⛔ The same three gates.
  ⇒ `Untagged` and `Unrated` still do not ship in ANY form until crab can reach it — not greyed, not
  "unavailable": a row that answers identically on every box for every file forever is the probe the
  VOLUMES entry refused.
- ◐ **Smart folders** — Recent, Duplicates, Untagged, Large & old, Raw only, Unrated. daimon 2.5.4
  ships six as saved queries with counts. ⚠ The canvas defines none, so "Large & old" and "Raw only"
  are daimon's reading, and saving a query replaces one. Duplicates *within a listing* is crab's
  (below); *disk-wide* it is the index's — whole-content SHA-256 in daimon.
- ✅ **Duplicate detection — SHIPPED (0.10.0).** `Shift+D` groups by content and marks all but the
  newest. ⭐ Done WITHOUT daimon, as this row always allowed: size is a free pre-filter (every entry
  is already stat'ed), so only a size collision is opened and hashed. ⛔ It MARKS; it does not delete.
  ⚠ Bounded 64 KiB read and a 64-bit hash, so `crab_dup_same` also requires equal sizes and crab says
  "duplicate", not "identical". The byte-for-byte compare is the honest next increment.
- ✅ **DECLARED — 2026-09-14, the operator's ruling, and the oldest open item in this file is now
  closed.** `cyrius.cyml` carries `[deps.daimon]` pinned at **2.1.3**; `cyrius deps` resolves 7 deps
  and `--verify` reports 50/50.
  ⛔ **Declared, NOT linked, and that is the shape of the dependency.** daimon is a BINARY
  (`[build] output = "build/daimon"`) and ships no `dist/` — there is no module to fold in, and
  there must not be: linking an agent orchestrator would put its HTTP server, scheduler and
  federation code in crab's address space for the sake of a query. crab reaches it over its **HTTP
  API** — daimon 2.3.0's own words, *"crab reaches it over HTTP"*. ⛔ The AF_UNIX socket this bullet
  named (`agent_ipc_new`) was REMOVED at daimon 2.3.3. Since daimon 2.4.4 it listens on 127.0.0.1:8090
  on agnos too (agnos >= 1.57.7); through 2.4.3 it listened on the NIC's address there.
  ⚠ **`modules = []`** since 0.10.5 — cyrius 6.6.13's spelling for declared, not linked: the tag is
  cloned and commit-pinned, nothing is folded. The pin records which daimon crab's protocol is written
  against, which is what a pin is for.
  ⛔ **And crab still runs without it.** The index is an enrichment, not a precondition: a box with no
  daimon lists, copies, moves and deletes exactly as today, and the M7 surfaces must report that the
  index is unavailable rather than failing — the rule the preview already follows for a file it
  cannot decode: say which kind of nothing this is.

### M8 — Assisted search (the v1.0 surface)

⚠ **0.14.0 on the ladder above** (0.11.0 went to the 6.7.9 pin release, 0.12.0 to whole names in folders and 0.13.0 to the
tree and the toolbar), and the
last feature release before 1.0.

1b, **as a mode over every view**. ⭐ The mode is there since 0.13.0, with names for a source (`src/find.cyr`): the field, the pane that
shows what was found, Enter to where it is. ⛔ Copy, rename and delete do not work on a found row yet, which ADR 0002 asks for: they
take a name in a folder, and a found row is a path from one.

- NL query bar (`invoices from last spring, the paid ones`), `⌘K` from anywhere
- Ranked results with a MATCH column; REFINE facets (Kind · Date · Size · Location)
- **WHY IT MATCHED** and **APPEARS IN** panels
- Dupes-within-result-set grouping
- ⭐ **`no external service` · `index stays on device`** — stated in the canvas UI, and it is a
  promise the implementation must actually keep — and daimon keeps it: no byte leaves it.
  ◐ **Gate: daimon — cleared at 2.5.6; what is left is a table.** `GET /v1/files?q=…` ranks files (BM25 over names
  and, opted in, the first 64 KB of content), and each result carries its rank, a `why` sentence built
  from what matched, and the tags and smart folders it appears in; the answer carries the Kind · Date ·
  Size · Location facets with a refining query each, duplicates among the results, and its cost.
  `POST /v1/files/smart` saves a question as a folder. Since 2.5.6 it ranks by meaning as well, as the canvas's *"vector + name match"* asks, when its
  owner gives it a table of word vectors (`--index-vectors`); without one it ranks by words, and
  `cost.method` says which. ⛔ **No table ships with agnos**, so there it would rank by words. ⇒ Shipping
  M8 on words, labelled as words, or waiting for a table on the image, is the operator's call. ⛔ And
  every M7 gate stands in front of it.
- `SAVE AS → Smart folder…` closes the loop back to M7.

---

---

## ⛔ Everything gated on another repo, in one table

> **Read this before planning a slot.** A gate is a claim about a *different repository*, and claims
> about other repositories go stale without anything failing. ⇒ **Re-derive before believing.** The
> `verified` column is when the claim was last actually checked against the repo.
>
> ⛔⛔ **SEVEN FALSE GATES ARE ON RECORD, AND THEY WERE WRONG IN FOUR DIFFERENT WAYS.** About
> *existence*: M4's write syscalls (real since agnos 1.41.3), COLUMNS (never dhancha's at all). About *price*: thumbnails ("no image decoder"
> when chitra shipped one — and the real obstacle was a cost no gate line mentioned). About *which
> half was missing*: proportional text (the plumbing existed; advance widths did not), and **M7**
> (called UNGATED once daimon was declared, then blocked only on daimon's agnos build — the build
> now exists; the file-index surface never did). About *where*:
> drag ("gated on nothing" when it was gated, elsewhere). And one was **real but MIS-NAMED**: the
> menu bar needed a horizontal selectable strip, not a `MENU BAR` kind.
>
> ⛔⛔ **AND ONE REAL GATE WAS STRUCK OUT AS FALSE: the sidebar's "dhancha TREE".** It stood on this list from 2026-08-31 to
> 2026-12-31 because "every piece existed", and every piece of a flat list did. The canvas draws a tree (1a is titled *"tree
> sidebar"*, with `projects` open and `cyrius` and `agnos` below it), and a file manager without one is wrong (operator,
> 2026-12-31). What was re-derived was whether crab could build *something*, not whether it was what had been drawn.
> ⇒ **Hold a gate against the canvas before calling it false.** dhancha 0.16.0 has the TREE, and crab uses it.
> ⇒ **A price is not a gate, and a table of gates invites reading one as the other.**

| item | milestone | gated on | verified |
|---|---|---|---|
| ✅ Proportional text | M5 → **0.9.0, SHIPPED** | ⭐ rekha 0.3.6 added the advance widths; dhancha 0.9.27 consumes them. ⭐ **0.8.8 gave the 9 one reader**, **0.8.10 derived every width from the font** and proved it against a synthetic proportional face. ⛔⛆ **The remaining gate is NOT crab's and this row said "gated on nothing" until 0.8.10 checked**: there is no TrueType face anywhere in the stack and nothing stages one onto the target (**agnos** + an operator licence ruling), and dhancha's scalable draw allocates a full-surface canvas per label per frame outside the arena (**dhancha**). See *What actually blocks 0.9.0*. | 2026-09-13 ⛔ **re-derived — the gate was real and mis-stated** |
| The 🦀 **glyph** | M6 → later | ⛔⛆ **STILL CLOSED, AND 0.9.0 DID NOT OPEN IT — this row said the face would.** One wall stands: the shipped face has no glyph for U+1F980. Two fell: `dh_draw_text_ink` decodes UTF-8 since dhancha 0.10.4, and rekha reads a cmap past U+FFFF (formats 12 and 13; crab pins 1.3.1). So the crab reaches the cmap and the cmap has nothing; under kashi it draws `?`. ⭐ **The open road is CANVAS**, which crab already ships for thumbnails (`dh_canvas_new(&crab_thumb_draw, pix)`) — an icon is a glyph with no font. **0.9.1 shipped the DOOR** (three filled boxes) and left the crab for whoever wants to bake a bitmap. | 2026-12-26 ⛔ **re-derived again — two of three walls fell, one stands** |
| Local index · tags · smart folders (and their sidebar rows) | M7 → **0.10.0** | ◐ **daimon's SURFACE EXISTS since 2.5.4** — `/v1/files`: index, tags, ratings, smart folders, whole-content duplicates (the 2026-09-23 filing's items 1–4). daimon builds for agnos (2.6.0). ⛔ **Still gated**: nothing in agnos starts daimon with `--index-root` (**agnos**); no caller auth until daimon 2.7.x (**daimon**, and an operator call on whether to build before it); no HTTP client in crab (**crab**). ⚠ This row said **UNGATED** from 0.10.0 because daimon was *declared*; 0.10.1–0.10.3 said blocked on the *build*; 0.10.4–0.11.0 on the surface. Each was necessary. ⚠ crab must still run WITHOUT daimon: the index is an enrichment. | 2026-12-26 ⭐ **re-derived — the same three gates stand** |
| Assisted search | M8 → **0.14.0** | ◐ **daimon ranks files with *why*** (`GET /v1/files?q=…`, facets, APPEARS IN, duplicates in the set), by words since 2.5.5 and by meaning since 2.5.6 given `--index-vectors`. ⛔ **No word-vector table ships with agnos** (**agnos**). The query bar and the WHY column are crab's. ⛔ Every M7 gate stands in front of it. | 2026-12-26 ◐ **re-derived — daimon's side is done** |

⭐ **Closed gates are not listed.** GRID (dhancha 0.9.25), the menu bar's strip (0.9.26), thumbnails
(chitra, an operator ruling on price), sidebar PLACES and VOLUMES (agnos `mountlist`#104, minted
because crab filed rather than approximated), the idle poll's per-cycle buffer (dhancha 0.9.16) and
the compositor's claimed keys (aethersafha 0.16.25) all shipped; their reasoning is in the CHANGELOG
and in *Rules that outlive their milestone*.

⭐⭐ **THE ENTRY TO READ WHEN A GATE IS REAL AND THE TEMPTATION IS TO APPROXIMATE IT — sidebar
VOLUMES.** crab **could** have shipped a probe: the namespace was three fixed prefixes (`/`,
`/mnt/fat`, `/mnt/exfat`) and `statfs` validates a path. It **deliberately did not**, because a probe
hardcodes agnos's namespace into crab's binary, can only confirm strings crab already guessed, and
cannot see the aliasing that lists one volume twice when ext2 is absent. It filed the blocker
(2026-09-02) and shipped nothing meanwhile. agnos took **both** halves of the filing's advice and
credited it by name — that this is *"an enumeration because a probe cannot answer it"*, and that the
answer should **mint `mountlist`#104 rather than widen `mount`#11**, whose unused argument registers
carry stale values rather than 0. ⇒ **Declining to approximate is what got the right primitive
built.** ⛔ *We nearly filed the wrong syscall number: it is `mount`#11, not #23.*

**What is next**: see [the ladder to 1.0](#the-ladder-to-10--what-ships-next-in-order), the single
ordered answer. ⛔ Both of its remaining feature releases (0.10.0's second half, 0.14.0) sit behind
M7's three gates; nothing else on the ladder is open.

## Unfinished from earlier stages — what the 2026-09-02 completeness audit left

> ⛔⛆ **THIS SECTION EXISTS BECAUSE "SHIPPED" AND "FINISHED" HAD DRIFTED APART.** A five-probe sweep
> over M1–M6, the v1.0 criteria and every ⚠ marker in `src/` found **38 items** that were done enough
> to ship and never converted into work. ⇒ **The rule it enforces: a limitation noticed while
> shipping is an ITEM, not a comment.**
>
> ✅ **Two of its three batches are CLOSED.** The **eight correctness bugs** went in `[0.8.2]`, each
> mutation-proven — plus a ninth nothing had recorded: **recursive copy and recursive delete had
> never run in any shipped build**, because the idle tick called `crab_copy_step` (the single-file
> chunk loop) instead of `crab_op_step` (the dispatcher), which had **zero callers** under a comment
> reading *"THE single entry point the idle tick calls"*. ⛔⛆ **The suite was green throughout,
> because every walk test drove `crab_op_step` while the only caller that ships drove the wrong
> one.** ⇒ **A test that calls a different function than the shipping caller is not testing the
> shipping path.** The **six M6 interaction gaps** closed across `0.8.3` (the sidebar's keyboard
> route, the menu bar's two fit rules — and `Open`, dead on both menu surfaces because both arms sat
> BELOW the binding table), `0.8.5` (the pointer routes, the *you are here* marker) and `0.8.6`
> (`View`'s items). What follows is the third batch, and it is what is left.

### Absent affordances

- ✅ **REFRESH — CLOSED (2026-09-13), on `u`.** Both panes relist (selection kept by NAME, marks
  cleared, refused out loud during a transfer), PLACES and VOLUMES rebuilt, the sidebar cursor
  re-seated by exact path and section. `View ▸ Refresh`. ⛔ Not F5 — the compositor claimed it, and
  still owns `Ctrl+F5`. ⭐ Proven on QEMU.
- ✅ **A FLAG SURFACE — CLOSED (2026-09-13).** `crab --help` (also `-h`) prints usage, the flags and
  **the key list** — which existed nowhere in writing, since the menus carry six verbs and every
  other binding was discoverable only by being told. `crab --about` closes on the Ben-Stein line, as
  `docs/development/mascot.md` asks. An unknown flag names itself, prints help and exits 2.
  ⛔ **A flag is never ambiguous with a path** — `crab_path_usable` requires an absolute path, so a
  `-x` could only ever have been refused as "left path unusable", which names the wrong problem.
  ✅ **`--version` (also `-V`) since 0.12.0**: cyrius gives a program its manifest's version as
  `CYRIUS_PKG_VERSION`, and the manifest reads `VERSION`, so there is no second copy to drift. ⚠ On agnos the
  flags work at the shell (QEMU, 2026-12-26); the launcher spawns `/bin/crab` with no arguments, and a shell cannot open
  its window.
- ✅ **AN OVERWRITE POLICY — CLOSED (0.8.7): ask, per collision.** A collision **stops** the walk and
  names the file; `r` replace · `s` skip · `k` keep both · `Esc` stop, with `a` arming an **all** that
  applies the next answer to the rest. ⛔ Directories MERGE — only files ask, because that is where
  the answer destroys something. ⛔ Keep-both suffixes **before** the extension (`report (2).txt`) and
  tries until a free name is found. ⛔ Replace opens the source, then unlinks, then creates exclusively
  (0.11.2). ⚠ The policy resets
  every run: an armed `replace all` that survived would destroy without asking later.
- ✅ **`Go` — CLOSED (0.9.2), and all four recorded reasons were real defects rather than reasons to
  wait.** Its rows are every sidebar destination, picked through **one navigator** (`synth_goto`,
  mirroring `synth_u`) that the sidebar's own Enter now shares.
  · *"an 11-to-17 row drop-down is clamped and flipped over both the bar and the status line"* —
  `crab_mb_drop_fit_h` tests HEIGHT now, which no menu needed until one was as long as its model.
  **Six rows fit at 380×220**; longer is refused out loud rather than cut.
  · *"`d` is not consumed by the drop arm"* — **worse than recorded**: the arm handled six keys and
  let *every* other one through, so `c`, `m`, `r`, `n`, Backspace and Space all acted under the
  popup too. `crab_mb_drop_key` eats the mutating set, and an assertion ties that set to
  `crab_sb_key`'s so the two surfaces cannot drift.
  · *"two FAT volumes render as two identical rows"* — a volume is labelled by its **prefix**, which
  is unique by construction, rather than by a name two filesystems can share.
  · *"`Go ▸ Parent` would ship enabled-but-dead at `/`"* — **Parent is a VERB** (Backspace), not a
  destination, so it is absent everywhere rather than dead in one place.

### Recorded as facts, never as work

- ✅ **Names can hold capital letters — CLOSED (0.8.9).** This section carried it as a fact for five
  releases: *"`crab_key_char`'s shift flag is hard-coded to 0 at its only production call site."*
  aethersafha 0.16.25 forwards modifier edges on purpose — its own source says *"a client that wants
  Shift state has no other way to learn it"* — so what was missing was a crab-side latch, not a wire.
  `crab_shift_track` folds usages 0xE1/0xE5 into a **two-bit mask** (one bit per shift key: releasing
  one while the other is held must stay shifted, which a boolean loses) and the field reads
  `crab_shift_held()`. ⭐ Proven on QEMU — the ORDER of the latch against the modifier suppression is
  invisible to the suite and would have failed green.
- ✅ **Symlinks — CLOSED (0.9.3), and `sys_lstat` is called now.** ⛔ **readdir could never have told
  crab**: agnos's `ext2_readdir_at_sys` sets byte 63 with `if (ftype == 2) { t = 1; }` — one bit, DIR
  or not — so a link arrived indistinguishable from a file. ⭐ The stat sweep already visits every
  entry, so `lstat` costs **no extra syscall**; the kind goes into the type byte crab already had.
  ⇒ **Delete and move PRESERVE a link** (`unlink`/`rename` act on the link itself); **copy
  DEREFERENCES**, as `cp -r` does, now as a decision rather than an accident. Recreate is possible
  (`symlink`#63 + `readlink`#70, both with peers) and deferred: both are **ext2-only** and crab copies
  between volumes.
  ⛔⛆ **It found a real defect**: `crab_fs_delete` chose `rmdir` on `is_dir != 0`, so the moment the
  type byte had a third value every link would have been **undeletable**.
  ⭐ And the obvious fear is not real — a link cannot make the walk loop, because the walk descends
  only on `1` and a link is `2`.
- ✅ **The preview's synchronous 64 KiB read — CLOSED (0.9.4), and it was the smallest of three.**
  The read is on the idle tick (`crab_pv_step`, one file per tick, gated on `crab_preview_fit` so a
  too-narrow column reads nothing). MEASURED: **4 µs per keystroke, identical with an empty cache** —
  a miss is a lookup, never a read; and arrowing BACK is free, where the one-entry memo re-read
  everything. ⚠ The host figure understates agnos by ~100x: the cheaper *stat* sweep is recorded at
  ~1.1 ms/entry, which is why it was deferred too.
  ⛔⛆ **Moving it exposed two LIVE wrong-on-screen defects**, both measured before any change: the
  **thumbnail lagged one file behind** (the tick's `OK -> OK` gate drew no frame — 0.8.2's bug, obeyed
  by 1 of 8 render sites), and **`CAMERA: Canon EOS R5` stayed under a text file's name**. One root
  cause: the column read process-wide *"last touched"* state instead of the selection. ⇒ It is now a
  pure function of the selected path.
- ✅ **And the layering gate was half a gate — CLOSED (0.9.4), cross-cutting.** `render_test` includes
  `ui.cyr` alone so an up-call fails; an undefined **constant** is `error:` (it caught 0.9.3) but an
  undefined **function** is only `warning:` and the build exits 0. `ci.yml` fails on the warning now.
- ✅ **The batch-rename operators can be typed — CLOSED (0.8.9), and by the Shift work rather than by
  anything aimed at it.** The sheet advertised a language its own field could not produce: `#` is
  Shift+3 and `*` is Shift+8, and the whole shifted number row answered 0 under a comment reading
  *"the shifted row is symbols crab does not need"* — while crab needed two of them by name. The row
  is filled, all ten, and the suite pins `#` and `*` against `crab_batch_name` itself rather than
  against two literals, so the keyboard and the language cannot drift apart.
- ✅ **Pointer polish — CLOSED (0.9.5), and the premise was wrong.** The middle button never "did
  nothing": both `CRAB_PA_DISMISS` returns are button-BLIND, so it has closed popups since 0.8.5 —
  unasserted, while three doc sites said the opposite. It now also **marks the row under the pointer**,
  an ALIAS of `Space` rather than a verb of its own. ⛔ Chosen as the safest binding available: X11 is
  left/**middle**/right, so X11 muscle memory aims middle where crab's RIGHT lives and `Delete` is a
  row in that menu; a mark is self-inverse. **Button 3 observed on iron for the first time anywhere in
  this stack.**
  ⭐ The popup highlight follows the pointer, armed only after it MOVES (the popup is placed at the
  cursor and may FLIP above it), and OUTSIDE the popup restores the open-time choice rather than
  holding the last row swept.
- ✅ **And it fixed a live defect neither half was aimed at**: the context menu opened on an EMPTY pane
  with **no highlight at all** — `menu_sel = 0` is `CRAB_MI_OPEN`, which is greyed when the pane is
  empty, so `dh_list_select` refused it and `Enter` did nothing. `crab_menu_first` is the twin the
  menu bar's drop-down has had since 0.8.6.
- **Compositor-side focus is a left-button gesture**, so a right-click reaches an unfocused crab
  without focusing its window — aethersafha's policy, not crab's.

## Cross-cutting (not a milestone — do these continuously)

> ⛔⛔ **NOTHING IN THIS SECTION IS A RELEASE, AND IT MUST NEVER BE GIVEN A VERSION NUMBER.** Gates,
> automation, lint policy and doc currency are how crab keeps working; they are not what crab ships.
> A version says what an operator can now DO. ⇒ This work rides along with whatever milestone is in
> flight — it does not get a slot of its own.

### Rules that outlive their milestone

Pulled out of M1–M4 when those sections collapsed, because each still governs work not yet written.

- ⛔⛔ **crab OWNS ITS INTERACTION STATE — it does not use `dh_dispatch`.** Operator ruling
  2026-08-27. dhancha tracks a press as a **widget pointer**, and crab rebuilds its whole tree every
  frame with the arena rewinding underneath it. crab tracks **pane index + row index** instead.
  ⚠ **It cost three dhancha features**: `dh_dispatch` itself, drag (`_dh_drag_src`) and `TEXTINPUT`
  (a per-widget buffer on an arena'd widget — 0.7.5 owns the edit buffer instead, and since 0.12.2 a `TEXTINPUT` draws it). **Three features,
  one assumption: a retained tree.** ⭐ **dhancha 0.9.24 fixed the CAUSE** with stable widget keys
  (`dh_widget_set_key` + `dh_surface_set_root` re-binding), so all three are usable under an arena
  now — and crab uses none of them. Adopting `dh_dispatch` would relitigate the ruling, which is the
  operator's call and not a consequence of the fix. ⚠ crab would also inherit a key-space mismatch:
  `DhKey` is puka's ASCII sym space and crab reads HID usages.
- ⛔⛔ **NEVER `sys_sleep_ms` IN THE AGNOS EVENT LOOP.** It `preempt_disable()`s, so a 0.5.0 draft
  froze the entire desktop — placed 2, presented 0 — while the host suite was 37/37 green. The
  shipped primitive is `sys_pause` (#14). ⚠ The loop is inside `#ifdef CYRIUS_TARGET_AGNOS`, so
  **no host test can see this**: any change to it needs an on-target run before it is claimed.
- ⛔ **A host build proves nothing about the event loop.** The whole key-handling region is inside
  that same `#ifdef`, so a brace error there compiles **clean** on the host and fails only on
  `--agnos`. It happened at 0.7.5. **Build both targets, every time.**
- ⛔ **`src/ui.cyr` sits BELOW `src/app.cyr`, and the render path must never reach up.**
  `render_test.cyr` and the suite include `ui.cyr` **alone**, so a render-path call into `app.cyr`
  compiles through `main.cyr` and leaves `render_test` with undefined symbols. This happened **three
  times in one milestone**. Anything the render path touches lives at or below `ui.cyr`.
  ⭐ **The remedy is to MOVE THE FUNCTION DOWN, not to thread a parameter** — the fourth instance
  (2026-09-13, the *you are here* marker needing `crab_path_within`, which lived in `app.cyr`) was
  fixed by moving it to `path.cyr`, where its only other caller — the copy-into-itself guard —
  reaches it unchanged. One containment rule, two callers, no copy.
- ⛔ **DOTFILES ARE NOT HIDDEN, DELIBERATELY.** Hiding them is only safe when there is a way to
  reveal them, and crab has no such affordance and no settings surface to put one on. A file manager
  that silently omits files is worse than one that shows too many.
- ⛔ **Directories-first is unconditional and outranks the sort key.** Interleaving them by name
  means hunting for the one folder among a hundred files.
- ⛔ **crab names NO colour.** It reads `dh_theme_*` and declares only which parts of the UI accent
  may tint. See [ADR 0001](../adr/0001-compositor-owns-theming.md). The pressure to break this
  arrives as "just this one shade" — in 0.7.5 it arrived as a progress bar and a menu, and both were
  answered by putting the colour in dhancha or rupa instead.
- ⚠ **A milestone closing with gated items is the normal shape here.** M2 shipped 5 of 7, M3 shipped
  4 of 7. Calling that "done" is a lie and calling it "not shipped" is another.
- ⛔ **MOVING THE CYRIUS PIN — the procedure, with 6.6.6 (0.10.2) as the precedent.** A pin move
  is a release of its own and never rides with feature work; these are the steps, in order, and
  every one produced a number at 0.10.2 that the CHANGELOG records.
  1. **Read the toolchain's changelog for consumer-visible shapes, then grep crab for each.** At
     6.6.6: `#define` (0), `struct`/`async fn`/`operator` (0), a duplicated top-level `var` name
     across the five files (0), a comment whose first word begins with an attribute or directive
     name (0 — the `#if…` hits are real `#ifdef`s), `O_APPEND`/`O_TRUNC` outside `lib/` (one
     `AO_TRUNC`, the agnos arm of `crab_fs_open_w`, and no PE target). The build is the gate; the
     greps say where to look when it goes red.
  2. **Rebuild the CURRENT tree from its TAGS first** — every `path` line disabled — and confirm it
     reproduces the last cut's artifacts byte-identical. ⛔ At 0.10.2 the untouched checkout did not
     build at all: `../dhancha` had moved ahead and `path` won. Without this step the baseline is
     whatever the siblings happen to be.
  3. **Move the pin alone; keep the old dep tags; build.** That isolates the toolchain's effect:
     +180 KB each at 6.6.6, all of it the stdlib snapshot (sankoch 2.8.0), and the `large static
     data` advisory appearing.
  4. **Then the deps**, each verified three ways before the manifest moves (remote highest tag,
     sibling on that tag, lock commit == remote commit for the tag-only ones), and the deps that must
     move TOGETHER moved together (rekha pins sadish exactly). Enumerate crab's own call sites into
     every moved dep and compare each signature old-bundle vs new — 8 at 0.10.2.
  5. **`rm -rf lib && cyrius deps`** — CI's shape, not `lib sync` — then `cmp` EVERY stdlib file
     against `~/.cyrius/versions/<pin>/lib`, not the declared subset (the 0.7.7 lesson), and every
     bundle against its sibling's `dist/`. List what arrived and what left.
  6. **Every gate, and the two that `cyrius test` does not run**: `render_test` built explicitly
     with its log grepped for `undefined function`, and **the pixel diff** — the 640x220 dump before
     vs after, `cmp` clean or a named reason. Then check 4 (paths off, byte-identical both targets).
  7. **QEMU** — the face harness at minimum (the scalable path is invisible to every host gate), the
     pointer harness for the event loop. Then `state.md`'s *Toolchain*, *Dependencies*, *Targets*
     and *Tests* in the same commit as the CHANGELOG — the 6.6.4 move was never written into
     *Toolchain* and it asserted 6.6.2 for seven releases.

### Testing and CI — what the gate does, and what it still cannot see

⭐ **CI runs ten steps** — `deps --locked` + `deps --verify`, host build, the program's `--version` against `VERSION`,
**`--agnos` build**, `cyrius test`,
**`render_test`**, `fuzz`, a per-file `fmt --check` loop, `coverage --min 82`, and `vet` + `deny`.
`release.yml` gates on that workflow, so a tag inherits all of it. What it deliberately omits, and
why, is recorded in `ci.yml` itself.

**Still to automate — none of it a release:**

- ✅ **The `path`-wins-over-`tag` re-verification — CLOSED at 0.11.0, by the toolchain.** From cyrius
  6.7.6 a default build builds the tag and checks its commit pin whatever `path` says (measured on
  crab's manifest: four live `path` lines, the tags built, a `hint:` line naming them), and CI runs
  `cyrius deps --locked`, which refuses a lock or `lib/` that differs from what the tags resolve. The
  class 0.4.13 and 0.7.6 shipped needs no hand check any more.
- ✅ **Verify the daimon tag — CLOSED at 0.10.5.** `modules = []` clones and pins it: `tag = "9.9.9"`
  fails `cyrius deps` (rc=1). Through 0.10.4 only a hand `git ls-remote` caught a phantom.
- ✅ **The vendored tree is checked whole — CLOSED at 0.11.0, by the toolchain.** `cyrius lib sync` walks only the
  declared `[deps].stdlib` set, so transitive leaves used to go stale across a bump in silence. CI's `cyrius deps
  --locked` compares every file of `lib/` with what the tags and the pin resolve, and the pin procedure above rebuilds
  `lib/` from nothing. ⚠ A bump can still add a file nobody has committed: `git status lib/`.
- **Enforce `state.md` currency.** It has rotted three times, once across eleven releases, and the
  file diagnoses why itself: nothing gates it. The same absence let `handoff.md` carry a table six
  rows wrong and `README.md` § Status be wrong in both directions.
- **Decide whether `cyrius lint --strict` becomes a gate.** It works (exit 2). The price is
  reformatting **170** over-long lines (>120 cols, measured 2026-12-26) — **3** in `src/app.cyr`, **14** in
  `src/main.cyr`, **142** in `tests/crab.tcyr`, **11** in `tests/crab.fcyr`. ⚠ It was **83** at 0.7.7 and has
  doubled since, almost entirely in the SUITE rather than the event loop — so the "widest mechanical
  edit in the most sensitive file" framing no longer holds; the cost is now mostly in tests.
  **Re-count at the cut, never quote this number.** ⛔ Its own change, suite run before and after.
- **Bring the agnos/iron harness into this repo.** Both real defects crab has ever shipped were
  agnos-runtime behaviour no host test can see. ⭐ Three more joined the pair in
  `agnos/scripts/harness/` on 2026-09-13 — `crab-pointer-test.py` (the pointer routes, the refresh
  key, and the chrome-key contract as a **gate**: bare F10 must open crab's bar, bare Esc must not
  quit, Ctrl+Q must), `crab-columns-test.py` (0.8.8: `g` reaches the fourth view, the parent is
  listed and named, **and the memo holds** — redraws must not re-list, which is the arm that keeps a
  readdir off the render path) and `crab-shift-test.py` (0.8.9: `Shift+A Shift+B Shift+3 Shift+8`
  must commit exactly `AB#*`, which gates the latch, **the ORDER of the latch against the modifier
  suppression** — invisible to the suite and green either way — and both batch operators at once).
  Still there, still not here.
  ⚠ **The shift harness's first run measured the harness, not crab**: a blind `n` retry typed literal
  `n`s into the name it was asserting on. That is what earned crab's `crab: edit open <label>` line.
  ⇒ *A retry with no oracle is a mutation the harness performs on its own subject.* ⚠ Its header carries seven lessons about driving
  crab under QEMU — the Enter burst spawns a second compositor; DOWN bursts wrap; hold keys across
  the per-frame drain; the pin needs its own frame or the cursor folds to (0,0); derive where to
  press to MISS a popup; a pick can open a sheet whose scrim blocks the pointer; report which verb
  ran rather than assuming — and every one of them cost a QEMU run to learn.

The parts a green CI still does not prove:

- ⛔⛔ **`src/main.cyr` IS COMPILED BY THE GATE AND EXECUTED BY NOTHING.** 1,221 of its 1,494 lines
  are inside one `#ifdef CYRIUS_TARGET_AGNOS` with **no `#else`**, and nothing includes the file —
  so the entire key-dispatch table is untested on *every* target, not merely unbuilt on one. Five of
  the six defects 0.7.7 fixed lived there. ⇒ **A decision that lands in that region must be lifted
  into a function the suite can reach**, the way `crab_transfer_plan`, `crab_menu_row`,
  `crab_tray_h`, `crab_drag_targets` and `crab_two_panes_fit` were. The event loop keeps the wiring.
- ⛔ **A gate that covers one state proves one state.** crab's zero-allocation assertion rendered
  twenty frames with no overlay open, so a 32 B-per-frame leak in `crab_overlay` shipped for three
  cuts with a green suite. Arms now exist for the menu, the sheet and the preview. **A new
  render-path branch without an arm here is a new blind spot, not a covered feature.**
- ⛔ **Prove a new test can FAIL before believing it.** Three tests could not fail in their first
  draft and only mutation said so; the fuzz harness's own first draft was vacuous, seeding two of
  four formats while printing `fuzz: ok`. Every 0.7.7 fix was mutation-proven for this reason — and
  that run also exposed a defect in one of the new tests, whose cleanup assumed the code under test
  had worked. **Size a fixture against the mechanism, not for comfort.**
- ⚠ **An out-of-bounds read does not crash in this stack.** The allocator is a bump allocator over a
  large mapped heap, so reading past a buffer returns garbage rather than faulting. A poison tail
  catches overreads that reach the OUTPUT; guards whose bytes only reach control flow are caught by
  nothing, and two EXIF guards sit in exactly that position. They are kept and labelled.
- ⚠ **Still uncovered by the fuzzer**: `crab_readdir_into` (agnos-only, needs a syscall) and the
  write layer's path join (`crab_join_n`). ✅ `crab_batch_name`'s pattern expansion IS covered — a
  round drives arbitrary patterns with `*` and `#` biased in, and holds the NUL-inside-cap contract
  on the refusal path as well as the accepted one.
- ⚠ **No host test can see the agnos event loop**, and both real defects crab has ever shipped were
  agnos-runtime behaviour. ⭐ **QEMU does see it, and it is run now** — three harnesses drive crab on
  a real kernel (listing, resize, pointer). ⛔ **Iron still has not seen anything since 0.7.0**, and
  QEMU is explicitly not a control for timing- or pressure-dependent behaviour: the harness README
  records a lossy-queue failure that killed a client on iron and reproduced not at all under QEMU.

### Documentation debt

- ⛔ **Re-read `README.md` § Status at every release.** It has been wrong in **both** directions —
  "Scaffold." long after the GUI shipped, then "read-only" long after the write layer did — and the
  cause was identical both times: written once, correctly, and never re-read at a cut. Nothing gates
  it, which is the same absence that let `state.md` rot three times.
- **Write ADRs for the ⛔ invariants that still live only in source comments.** A comment dies with
  the line it annotates. The shortlist is *Rules that outlive their milestone*, above; five ADRs
  exist so far.
- **`docs/benchmarks.md`, written from the bench harness.** A v1.0 criterion, and the harness half is
  done — it measures the sort at 1024, at 256 and at the real iron 122. Nothing writes the document.
  ⚠ Record the machine, `cycc --version` and the run-to-run spread; merge/256 was seen swinging
  87.4 → 92.4 µs a minute apart, and a bare number becomes the next stale claim.
- **`docs/examples/`** — declared, holds only `.gitkeep`, and a v1.0 criterion.

### Small, cheap, unblocked

None of these is a milestone or a release; each is one change, ridden along with whatever is in
flight.

- **Give the stat trace an arm that works where it is needed.** On agnos the compositor spawns crab,
  so `CRAB_STAT_TRACE=1` set in a shell never reaches it.

---

## Out of scope for v1.0

- **A theme switcher, a palette, or any crab-owned colour UI** — the compositor owns theming. This is
  the most likely thing to be asked for and the answer is architectural, not a preference.
- **Windows as a target** — `--win` does not build, and that is parked: `lib/setu.cyr`'s shared buffers use `O_CLOEXEC`,
  `O_NONBLOCK` and Unix error names that cyrius's Windows peer does not define. crab is an AGNOS desktop application.
- **Network / remote filesystems** — crab is local-first by design.
- **A plugin system.**
