# crab — Roadmap

> What is still to be built, in order, up to 1.0. What shipped is in [`../../CHANGELOG.md`](../../CHANGELOG.md), what is true now in
> [`state.md`](state.md), and what the next session has to know in [`handoff.md`](handoff.md).
>
> ⭐ **Starting a slot? [The ladder](#the-ladder-to-10)**: one list, each entry a release, named by what an operator can newly do.
>
> ⛔ **THIS FILE HOLDS OPEN WORK ONLY** (re-cut on 2026-12-31, from 774 lines, most of them about what had shipped). A release that is cut
> leaves it in the same commit. Its story belongs in the CHANGELOG and its reasons beside the code.
> ⛔ **A release is what somebody can newly do.** Gates, automation and documents get no version: they ride along
> ([Cross-cutting](#cross-cutting-do-these-continuously)).

## The north star

crab is built after [`Crab File Manager Mockups.dc.html`](../../Crab%20File%20Manager%20Mockups.dc.html) at the root of the repository: three
directions, each drawn full-screen (1280×768) and small (420×560). **All three are absorbed on the way to 1.0**; they are not alternatives.

| direction | what it gives | where it is |
|---|---|---|
| **1a** the two panes | the shell: tree sidebar, toolbar, panes, status line | in, but for 0.15.0 |
| **1c** the dense view | columns, the large preview, the gallery, transfers, volumes, menus | in part; 0.16.0 and 0.17.0 |
| **1b** by meaning | asking in words, ranked results, why each one matched | 0.18.0 and 0.19.0 |

⛔ **THE CANVAS IS THE SPECIFICATION.** What it draws and crab does not have is missing, and not unnecessary (operator, 2026-12-31). To see it as
drawn, render it in a browser without its `support.js`, one direction at a time by its anchor (`#1a`, `#1b`, `#1c`, `#2a`, `#2b`).

### What is settled

1. ⛔ **The compositor owns theming.** crab names no colour, has no switch and no palette, and draws in the theme the desktop says it shows. The
   light and the dark shell of the canvas are two states of the desktop ([ADR 0001](../adr/0001-compositor-owns-theming.md)).
2. ⛔ **A find is a mode of a pane and not a view of its own** ([ADR 0002](../adr/0002-semantic-find-is-a-mode.md)). One list, which every view
   draws. Finding by name is that since 0.13.0, and finding by meaning is another source for the same rows.
3. ⚠ **1b is the surface for asking**, with its facets and its panels, and not the shell. The shell is 1a's.
4. ⛔ **The accent marks where the keys go, and nothing else** (operator, 2026-12-26). A marked file has a bar at its left edge, where the canvas
   tints it.
5. **Two panes become one where they would lose a column**, below about 600 px. The number comes from crab's own columns, not from the drawing.
6. **One view for both panes**, though 1a draws a list beside a grid: two panes in different modes is something one has to remember.

### What the canvas draws and crab does not

Compared 2026-12-31 by rendering both. ⚠ An entry leaves this table when it ships.

| the canvas | crab | release |
|---|---|---|
| a crab on the button that opens the menu, with its name beside it, and one in the status line after *Bueller…* | three bars, and no crab | Icons |
| *real icon set to be dropped in*: the chips were put there to hold its place | a folder of two boxes, a page with two letters of the ending | Icons |
| one pane at a time has tabs with names: "A · src", "B · media", "5" | the letters A and B | 0.15.0 |
| in a small window the sidebar is a drawer over the pane | it stands beside it and takes two fifths | 0.15.0 |
| the preview is half the window: a large picture, owner and volume, *Copy to B* and *Rename…* | a column of 153 px with a picture of 64×64 | 0.16.0 |
| the gallery is one large picture over a strip of small ones | a grid of small ones | 0.16.0 |
| *Duplicate*, *Move to trash*, *Sort*, *Filter* | neither of the first two; `s` sorts | 0.17.0 |
| the transfers are a list, each with a bar | one tray for the one that runs | 0.17.0 |
| smart folders, tags, the index, suggested tags | duplicates in a listing | 0.18.0 |
| 1b, and *semantically near* in 1a | a find by name | 0.19.0 |

## The ladder to 1.0

> ⛔ **The order is the commitment and the number is not.** Numbers have moved four times. Derive the number again at each cut, from what is in it.

| release | what somebody can newly do | blocked by |
|---|---|---|
| **Next · Icons** | tell a folder, a picture, a program and a text apart at a glance; find the menu by its crab | rekhachitra, which reads SVG, and a tree's row in dhancha |
| **0.15.0 · One pane at a time** | know what the other pane has without going there; have the tree in a small window | nothing |
| **0.16.0 · Looking at files** | see a picture large, and what a file is, and act on it from there | nothing |
| **0.17.0 · Working on files** | duplicate a file, get back what was deleted, copy and rename what was found, sort by pressing a heading | trash: a decision, below |
| **0.18.0 · The index** (M7) | tags, smart folders, duplicates over the whole disk | ⛔ agnos and daimon, below |
| **0.19.0 · Asking** (M8) | ask in words, and see why each answer matched | ⛔ 0.18.0, and a table of words |
| 🏁 **1.0.0** | — | [the criteria](#v10-criteria) |

### Next · Icons

Decided by the operator on 2026-12-31: part of the icon work for all of AGNOS, which comes right after the desktop's new pointers. ⚠ It has no
number yet. It gets one at its cut, and what is below it moves then.
- **The crab**, drawn at last: on the button in the place of the three bars, with the menu's arrow beside it, and small in the status line.
  Bueller stays as quiet as [he is meant to be](mascot.md).
- **Folders and files**: a folder, an open one for the tree, a link, and a file by what it is (text, picture, sound, video, archive, program,
  source). An ending that none of them knows keeps today's page with its two letters. In a list at 16 px and in the gallery at 44
  (`src/pictures.cyr`), and the places and volumes of the sidebar with them.
- ⛔ **In the theme's ink, like every other mark** ([ADR 0001](../adr/0001-compositor-owns-theming.md)), the crab as well, and in the ink of the
  accent on the row that has the keys.
- **From SVG files**, through **rekhachitra**, which reads them over sadish, and smooth at the edges. One set for the whole desktop, so that a folder
  looks the same everywhere: crab uses it and does not own it. Where the set is missing, crab draws what it draws today.
- **Chosen by the operator on 2027-01-01, out of four:** folders and the crab are solid, files are drawn in lines. So a folder stands out from the
  files at a glance. Fifteen drawings on a grid of 24, with lines 1.5 wide that fall on whole pixels at 16: folder, open folder, home, disk, file,
  text, source, font, picture, sound, video, archive, program, link and the crab.

### 0.15.0 · One pane at a time

- Tabs in place of A and B, where one pane is shown: each with the name of its folder, and how many entries (2a).
- The sidebar as a drawer in a small window: over the pane, which is dimmed; Esc, a press beside it or a choice closes it (1a, small).
- The preview below the list in a small window (2a, small).

### 0.16.0 · Looking at files

- The preview takes half the window beside one pane (1c, 2a), with a large picture. ⚠ A picture larger than 64×64 needs a cache of another size;
  what a decode costs is the table in `src/app.cyr`, and about 1024×1024 is the most it takes today.
- The owner, the rights and the volume; *Copy to B* and *Rename…* as buttons.
- The gallery as one large picture over a strip of small ones (1c).

### 0.17.0 · Working on files

- Copy, move, rename and delete on what was found, which ADR 0002 asks for. ⛔ By giving the verbs the folder and the name apart, and not by
  letting a name have a `/` in it.
- *Duplicate*, beside the original.
- *Move to trash*. ⛔ **To be decided first**: where it is on a system of several volumes, and who empties it.
- Transfers as a list (1c), when more than one can wait.
- A press on NAME, SIZE or MODIFIED sorts by it; *Filter* (1c) narrows a listing by its names.
- Duplicates in a listing compared byte for byte. Today the first 64 KB and the size have to be the same, and crab says "duplicate" and not
  "identical" for that reason.

### 0.18.0 · The index (M7)

daimon has all of it since 2.5.4, under `/v1/files`: an index of the files below the operator's roots and its state, tags and ratings with
suggestions, six smart folders with counts, and duplicates by whole content.
- ⛔ **Nothing on agnos runs it.** daimon has to be started with `serve --index-root DIR`, and only agnos's smoke scripts start daimon at all.
- ⛔ **Its API does not ask who calls** until daimon 2.7.x: anything on the machine can read what the index holds. Whether to build before that is
  the operator's call.
- crab has no client: HTTP to 127.0.0.1:8090 is the first step, and it is crab's own (`net` and `http` are in the standard library).
- ⛔ crab runs without daimon as it does today, and then says that there is no index. It keeps none of its own.
- ⚠ A machine that may have a battery reads as *unknown* on agnos, and an index walk runs there, though the canvas has it pause.

### 0.19.0 · Asking (M8)

daimon ranks files for a question and says why, by words since 2.5.5, and by meaning since 2.5.6 when it is given a table of word vectors.
- The question in the field that finds by name today; a MATCH column; facets for kind, date, size and place; *why it matched* and *appears in*;
  duplicates among the answers; *Save as smart folder*.
- ⛔ **No such table comes with agnos**, so there it would rank by words. `cost.method` says which it did. Shipping it so, and saying so, or waiting
  for a table is the operator's call.
- ⛔ *No external service, the index stays on the device* is written on the canvas, and has to stay true.

### Not on the ladder yet

Each of these is real and has no release, because nobody has asked for it or because the way is not clear.
- **A Wayland window on Linux.** cylander has one. crab lists no folders there, so it would show two empty panes: the listing comes first.
- **Copy and paste of text** in the field of a rename and of a find. The clipboard is there (takhti).
- **Five files gone from `/bin`** on an agnos machine, 2026-09-03. The cause is not known and nothing has done it again
  ([the report](issues/2026-09-03-five-contiguous-bin-entries-deleted-on-agnos.md)).

## Gated on another repository

⚠ `verified` is when somebody last looked at that repository, and not when the claim was made.

| what | release | gated on | verified |
|---|---|---|---|
| the index, tags, smart folders | 0.18.0 | nothing on agnos starts daimon with an index (**agnos** 1.59.1); no caller identity before 2.7.x (**daimon** 2.6.0) | 2026-12-31 |
| asking by meaning | 0.19.0 | no table of word vectors comes with the system (**agnos** 1.59.1) | 2026-12-31 |
| icons from SVG files | Icons | nothing in AGNOS reads SVG yet: **rekhachitra**, over **sadish**, is begun and draws nothing so far | 2026-12-31 |
| a picture before a folder in the tree | Icons | a TREE's row is an arrow and a name (**dhancha** 0.16.0) | 2026-12-31 |

## v1.0 criteria

- [ ] All three directions of the canvas absorbed: the table above is empty.
- [ ] Green on iron, and not only under QEMU. ⚠ The last run of all of crab there was 0.7.0's, on 2026-08-30; single repairs were measured since.
      Both defects crab ever shipped were seen on iron only. ⛔ When there is such a run is the operator's to say.
- [ ] `docs/benchmarks.md`, written from the bench harness, which is there.
- [ ] `docs/examples/`, which is empty.
- [ ] An ADR for each rule below that lives only in a comment. Five exist.
- [ ] The security audit again. ⚠ The last ones are of 2026-08-31 and 2026-11-08, and since then a find reads every folder below a pane and names
      from the disk go into paths. ⚠ What no audit closes: chitra and sankoch, about 17,700 lines, read what anybody put into a picture, in crab's
      own process.
- [x] Reference coverage of 80 % or more, held by CI at 82.
- [x] The CHANGELOG, whole from 0.1.0.

## Cross-cutting (do these continuously)

> ⛔ **Nothing in this section is a release, and none of it gets a version number.** It rides along with whatever is in flight.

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
- ⛔ **The columns view has one parent beside the listing, and never a chain of driven columns.** The write layer has a source
  and a destination, and `active_pane` is a 0 or a 1 that every copy, move and delete is resolved against. A drag from one column into the next
  could plan the move of a folder into itself. If it is ever to be deeper, that is where the work is, and not in the drawing.
- ⛔ **crab reads HID usages.** aethersafha forwards them unchanged; dhancha's `DhKey` is puka's ASCII and Unicode space. crab is right
  because it never calls `dh_dispatch`, and what starts to would inherit the mismatch.
- ⛔ **A gate is a claim about another repository.** Such claims were wrong here eight times: that something was missing when it was there,
  that it was there when it was not, or that it was free. Ask it again before planning on it, and ask it **against the canvas**: the TREE was
  struck out because crab could build *something* without it, which was not what had been drawn.
- ⛔ **What another repository has to give is asked for and not approximated.** crab filed the need for a list of volumes and shipped nothing
  meanwhile; agnos made `mountlist`#104, and it can answer what a probe of three known paths never could.
- ⛔ **A limitation that is noticed while something ships is an item here, and not a comment.**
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

- **Enforce `state.md` currency.** It has rotted three times, once across eleven releases, and the
  file diagnoses why itself: nothing gates it. The same absence let `handoff.md` carry a table six
  rows wrong and `README.md` § Status be wrong in both directions.
- **Decide whether `cyrius lint --strict` becomes a gate.** It works (exit 2). The price is
  reformatting **170** over-long lines (>120 cols, measured 2026-12-26) — **3** in `src/app.cyr`, **14** in
  `src/main.cyr`, **142** in `tests/crab.tcyr`, **11** in `tests/crab.fcyr`. ⚠ It was **83** at 0.7.7 and has
  doubled since, almost entirely in the SUITE rather than the event loop — so the "widest mechanical
  edit in the most sensitive file" framing no longer holds; the cost is now mostly in tests.
  **Re-count at the cut, never quote this number.** ⛔ Its own change, suite run before and after.
- **Bring the agnos harness into this repo.** Both real defects crab has ever shipped were agnos-runtime behaviour no host test can see, and
  the harnesses that can are `agnos/scripts/harness/crab-*.py`. ⚠ Four of them count on a window of 380 by 220 (`crab-button`, `crab-door`,
  `crab-drop`, `crab-pointer`), which crab no longer opens. ⚠ What driving crab under QEMU has cost to learn: a burst of Enter starts a second
  compositor; a key has to be held over a frame, but not until it repeats; the pointer needs its time to arrive before a press; and a retry
  that does not look first types into what it is testing.

The parts a green CI still does not prove:

- ⛔⛔ **`src/main.cyr` IS COMPILED BY THE GATE AND EXECUTED BY NOTHING.** Most of it is
  inside one `#ifdef CYRIUS_TARGET_AGNOS` with **no `#else`**, and nothing includes the file —
  so the entire key-dispatch table is untested on *every* target, not merely unbuilt on one. ⇒ **A decision that lands in that region must be lifted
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
  agnos-runtime behaviour. ⭐ **QEMU does see it**, and every release is driven there. ⛔ **Iron still has not seen anything since 0.7.0**, and
  QEMU is explicitly not a control for timing- or pressure-dependent behaviour: the harness README
  records a lossy-queue failure that killed a client on iron and reproduced not at all under QEMU.
- ⛔ **A test that calls another function than the program does tests nothing.** Copying and deleting a folder failed on the first tick in every
  build up to 0.8.2 while the suite was green: it drove `crab_op_step`, and the event loop called `crab_copy_step`.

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

- **The stat trace cannot be switched on where it is needed**: on agnos the compositor starts crab, so `CRAB_STAT_TRACE=1` set in a shell never
  reaches it.
- **Newer tags**: chitra 1.5.0 (crab has 1.4.2). ⚠ By the procedure above, and not with a feature.

---

## Out of scope for v1.0

- **A theme switcher, a palette, or any crab-owned colour UI** — the compositor owns theming. This is
  the most likely thing to be asked for and the answer is architectural, not a preference.
- **Windows as a target** — `--win` does not build, and that is parked: `lib/setu.cyr`'s shared buffers use `O_CLOEXEC`,
  `O_NONBLOCK` and Unix error names that cyrius's Windows peer does not define. crab is an AGNOS desktop application.
- **Network / remote filesystems** — crab is local-first by design.
- **A plugin system.**
