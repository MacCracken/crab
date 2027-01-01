# crab 🦀

**Sovereign Cyrius-native file manager for AGNOS.** A dual-pane GUI file browser
on the native desktop stack.

⚠ The AI-native organization crab is *designed* around — semantic find, auto-tag and dedup on the
same sovereign memory substrate the rest of the desktop rides — is a **design target and is not
shipped**. Nothing in this README's § Architecture is a capability claim; § Status is.

Written in [Cyrius](https://github.com/MacCracken/cyrius).

## Why a crab

The hermit crab **carries its home** on its back and **reaches out** with its
claws — which is precisely what a file manager does: it carries your `$HOME` and
reaches out to grab, move, and keep your files. It's also a deliberate bit of
attitude:

- **Sea-arthropod parity on the Dolphin** — KDE went sea-*mammal*; AGNOS goes
  sea-*arthropod*. Same ocean, cheekier phylum.
- **Wearing Rust's own mascot** — 🦀 is Ferris, the Rust mascot. crab is the
  sovereign Cyrius replacement for the **Rust** file-manager interim (`yazi`).
  Naming the replacement after the replaced language's mascot is not a port —
  it's a trophy. *psst… what you gonna do.*

## Mascot

The crab has a name: **Bueller** 🦀 — Ferris (Rust's crab) → Ferris Bueller →
"Bueller." It implies Ferris without ever saying it, and hands the crab a deadpan
voice. The full rationale (don't flatten the layers) + the planned easter egg —
an idle-pane / `crab --about` deadpan roll-call, *"Bueller?… Bueller?…"* — live in
[`docs/development/mascot.md`](docs/development/mascot.md).

## Architecture (design target)

crab is another **view onto the sovereign memory layer**, not app-with-its-own-AI:

- **Dual-pane GUI** on the native desktop stack — `dhancha` (toolkit: widgets,
  flexbox layout, events) drawing via `sadish` (2D vector), in a window of
  `cylander`'s on the `aethersafha` desktop, which it reaches over `setu`.
  > ⛔ **Corrected 2026-08-03 — "the seam puka PROVED" is withdrawn, and the TCP transport is
  > RETIRED.** Two separate things, kept separate:
  > - **The withdrawal.** setu's transport was TCP on loopback:7700. **Before `net_src_for`
  >   (agnos 1.56.34)** it could not complete a compositor↔client handshake on an ordinary boot —
  >   agnos stamped `net_ip` as the source of outbound segments, so the SYN-ACK returned on a
  >   4-tuple the client's own conn could not match. The only test that passed in that era ran
  >   under the since-deleted `AETHERSAFHA_SETU_SELFTEST` kernel hook (`net_ip = 0x7F000001`),
  >   which made src and dst agree by accident. Claims resting on that smoke are FALSE GREENS.
  > - **What DID happen, un-rigged.** After `net_src_for`, on 2026-08-02, the honest harness
  >   `agnos/scripts/harness/aethersafha-clients-test.py` — which byte-scans the kernel and
  >   hard-exits if it carries any selftest hook — reached **`connected: 2, presented: 2`**:
  >   **crab itself** and setu's `present_probe` (staged as `/bin/puka`) both connected and
  >   presented. ⚠ Scope of THAT run: QEMU `-smp 1`, on the now-retired TCP path. ⛔ Both halves
  >   of the old scope note are superseded and are kept here only as the record of that day: 0.4.5
  >   (2026-08-07) proved crab at **`-smp 4`** on the channel band, framebuffer-confirmed, and crab
  >   has since run on iron. The `-smp 4` fault-kill was a property of the 2026-08-02 image alone.
  >
  > The retirement is **architectural, not a failure verdict**: a local display protocol has
  > nothing to route, nothing to checksum, no window to negotiate, and no business owning a port.
  > The replacement is the agnos **channel band** — syscall **`#97 chan_op`**, `VFS_CHAN = 11`,
  > kernel prefix `chan_*` (agnos `docs/development/planning/ipc.md` §9/§10). crab dials nothing:
  > the compositor mints a channel, endows one end and spawns crab already connected, and
  > `setu_connect` reads `AGNOS_CHAN`.
  > ⛔ **This paragraph said "the agnos socket (`anu`)" until 2026-08-26. THE CODENAME IS RETIRED** —
  > operator ruling 2026-08-05, *"a name is a distribution fact"*: a band that only ever appears as a
  > prefix inside one kernel has no repo boundary to cross. **`anu` resolves to nothing in the
  > kernel**, so a reader who searched for it found nothing and had no way to tell whether they were
  > misreading the code or the document.

  ⭐ **The text crab draws is `rekha` TrueType — Liberation Sans from the kernel's own
  `/fonts/default.ttf` — since 0.9.0**, with `kashi`'s CP437 8×16 bitmap as the fallback when no
  face loads. ⚠ A block here said the opposite from 2026-08-26 to 2026-09-21 (*"crab calls no
  `rekha_*` function anywhere … M5, gated"*) — true when written, false for twelve releases, and
  contradicted by the *Status* bullet below it the whole time. Cut, not annotated.
- **AI-native organization via `daimon`'s vector store** — semantic file finding
  (RAG), duplicate detection, auto-tagging by content, predictive organization.
  ⚠ **daimon is declared as of 0.10.0** (`[deps.daimon]`, 2.6.0), and it builds and runs on agnos.
  Since 2.5.4 it holds a file index with tags, ratings and smart folders, and it ranks files by
  words (2.5.5) or, given a word-vector table, by meaning (2.5.6). ⛔ crab does not use it yet:
  nothing on agnos starts its index, no such table ships with agnos, and crab has no client for it,
  so the surfaces below still wait.
  This is the **same substrate `mneme` rides**: crab is *files-as-memory* to
  mneme's *notes-as-memory*. It reads the shared index; it does not silo its own.
- **Local-first, no external service** — the whole point of a sovereign store.

## Status

**Shipping. It browses, it writes, and it previews.**

⛔⛔ **THIS SECTION HAS NOW BEEN WRONG IN BOTH DIRECTIONS, AND BOTH TIMES FOR THE SAME REASON: it
was written once, correctly, and never re-read at a cut.** It said **"Scaffold."** until 2026-08-26 —
false since 0.2.0, fifteen releases earlier. It was then rewritten to **"Shipping, and read-only"**,
which was true that day and was falsified by M4 five releases later, while still quoting a retired
256-entry cap and a stat figure the cap bump had quadrupled. Both are called out rather than quietly
overwritten, because a status line that under-claims misleads exactly as much as one that over-claims.
⇒ **Re-read this section at every release.** Nothing gates it — the same absence that let
`state.md` rot twice.

⛔⛆ **AND IN 0.8.2 IT WAS WRONG A FOURTH WAY, WHICH NO AMOUNT OF RE-READING WOULD HAVE CAUGHT.** Two
claims below — *"recursive copy and delete"* and *"in grid and gallery modes the arrow keys
navigate"* — described what crab was **built to do** and not what the binary did: the recursive walk
died on its first idle tick in every shipped build, and the gallery's arrows were never wired. Both
are true now.
⇒ **A status line can be false about behaviour its own source code appears to implement.** Re-reading
checks it against intent; only running the thing checks it against the program.

⭐ **Version, binary sizes, test counts and dependency versions are deliberately NOT here** — inlined
state rots, and this repo has watched it happen twice. They live in
[`docs/development/state.md`](docs/development/state.md), refreshed every release. **Picking the work
up cold? Read [`docs/development/handoff.md`](docs/development/handoff.md) first** — what is verified
versus merely built, the open items, and the hazards.

**What works today**: two panes over real `readdir` + `stat` — the stat sweep is **deferred off the
keystroke path** and fills in from the idle loop, so descending costs no syscalls (it cost ~1.1 ms per
entry under QEMU, so ~1.1 s at the 1024-entry cap it would otherwise pay on a keypress); keyboard navigation — switch pane,
move the selection, Enter to descend, Backspace to ascend — on a scrolling `dh_list`, plus **pointer
input, a mouse wheel, held-key repeat and compositor resize** (M2). `s` cycles four **sort** modes
(name · size · modified · kind, directories always first) across both panes, and the selection
**follows** you: Backspace lands on the directory you just left, and re-sorting keeps you on the same
entry. Panes start at `/bin` and `/` unless you name them: `crab [LEFT] [RIGHT]`. Rows are
**real columns with headers** — NAME · SIZE · MODIFIED — sharing one width spec so the header and
every row line up. NAME is the **remainder** column, so it grows with the pane; a truncated name is
still marked with `~`. ⚠ **Columns that do not fit are dropped, not squeezed**, and below 600 px the
second pane leaves entirely in favour of an A/B switcher — both thresholds derived from what a pane
can honestly show rather than copied from a mockup. Each name has an **icon** before it: a folder, a link,
or a file by what it is (text, source, font, picture, sound, video, archive, program), which its ending says.
A name without one in a `bin` is a program. An ending crab does not know is a page with its first two letters.
The **status line** says how many entries there are, how many are selected and how large they
are, and what is free on the volume; at its right are the name, size and date of the row under the cursor. ⛔ **Dotfiles are never hidden**, deliberately: hiding them
is only safe where there is a way to reveal them, and crab has no such affordance. crab opens its window on the
`aethersafha` desktop through `cylander` and presents on a real agnos kernel, observed under QEMU at `-smp 4`.

⚠ **crab has also run on iron, and both times it found a defect QEMU never reproduced** — an orphaned
window holding one of only sixteen system-wide GPU buffer slots, and a directory listing that dropped
82 of 114 entries in silence. QEMU is not a control for timing- or pressure-dependent behaviour.

**Writing and acting on files** (M4): copy, move, **recursive** copy and delete, rename, batch
rename, mkdir, and open. Multi-select with Space, a context menu that is a *discovery* surface rather
than a second set of verbs — every entry maps to a key binding that already exists — and a transfer
tray with a progress bar, a rate and an ETA. ⛔ **Long transfers are stepped off the idle tick and
Esc cancels them**, so a recursive copy never freezes the window.
⭐ **A toolbar** (0.13.0) — back, forward and up, the path as steps, a field to find with, the four views and the preview, when the window
has room for it. `[` and `]` go back and forward.
⭐ **Find by name** (0.13.0) — `/`, and what one types is looked for below the pane's folder, the nearest first. Enter goes to where it is,
Esc brings the folder back. ⚠ It reads the disk each time and keeps no index; finding by meaning is the roadmap's.
⭐ **`Go` on the menu bar** (0.9.2) — every place and volume the sidebar knows, one keystroke from the
bar. ⚠ Refused out loud rather than truncated when the window is too short to show them all.
⭐ **crab draws in a real proportional font** (0.9.0) — Liberation Sans, read from AGNOS's own
kernel-owned `/fonts/default.ttf`. A truncated name is cut where it actually stops fitting, measured
glyph by glyph, rather than at a character count that only describes a fixed-width face. ⚠ On a host
build there is no `/fonts`, so crab draws in the kashi bitmap face exactly as it always has.
⭐ **Typed names take Shift** (0.8.9) — capital letters, and the shifted symbol row with them, so the
batch-rename sheet's own two operators (`#` for the sequence number, `*` for the old name) can finally
be typed into the field that advertises them. ⛔ **A collision asks** (0.8.7): replace · skip · keep
both · Esc, with `a` arming an *all* that applies to the rest — lowercase and visible, because a
capital is a mode the prompt cannot show.

**Four views** (M5): `g` cycles **list → grid → columns → gallery**, or press one on the toolbar. The grid is names, three columns
instead of one; the **gallery** adds a thumbnail above each name. ⚠ In grid and gallery modes the
arrow keys navigate and `h`/`l` switch panes; in list mode nothing changes.
**Columns** shows the listing with a narrow **context column** beside it naming the parent directory,
with the folder you are standing in marked — so you can see where you are without leaving. ⚠ It is a
view of **one** pane (the A/B switcher still moves between them) and it shows nothing at `/`, where
there is honestly no parent. ⚠ In a window too narrow to hold both honestly the context column is
**dropped, not squeezed** — you keep the listing.
⛔ **A gallery never blocks on decoding.** Pictures are decoded one per idle tick and cached, so
opening a folder of a thousand files costs one frame and the thumbnails fill in as you look at them.

**The preview column** (M5): `p` opens a right-hand inspector for the selected entry — NAME · KIND ·
SIZE · MODIFIED · DIMENSIONS · CAMERA · SHOT, and a **thumbnail** for PNG, JPEG, GIF, BMP, ICO and CUR.
Where a picture is transparent, the window shows through. Of an icon file it is the largest picture.
Camera and shutter time come from a JPEG's EXIF, in either byte order. ⭐ Dimensions are read
straight out of the file header with no decoder at all; thumbnails go through `chitra` and are
**decoded off the idle tick**, so neither ever lands on the arrow-key path. ⚠ **The width rule is
derived, not drawn**: the preview may not cost a pane its SIZE column, so it needs a window of
303 px and refuses out loud below that.
⛔ **A thumbnail has a memory limit, and it goes back** (0.12.0). crab refuses an image larger than
~1024×1024 *from its header*, before decoding any of it, and says so rather than showing a blank square; what
it says of a file over 4 MB is under *What does not*.
Each decode gets its own memory and returns it when the picture is made or refused, so pictures never run
out: until 0.12.0 they stopped for good once a session's decodes had used 32 MB. When the system itself has
no memory to give, the preview says *out of memory* and crab asks again after two seconds.

**What does not**:

- **Thumbnails stop at about 1024×1024**, and a larger image says *too large to preview* instead of showing
  one. A decode can want five times its picture's memory, and the window waits for it. The measurements are
  in `src/app.cyr`. ⚠ crab reads only the first 4 MB of a file, and a picture cut there can say *cannot
  decode* instead: an uncompressed BMP over 4 MB does.
- **What was found cannot be copied, moved, renamed or deleted where it is shown.** Enter goes to it, and there it can.
- **Columns shows one parent, not a chain of them.** It is a view of one pane with its parent beside
  it, not a miller view several folders deep.
- **The sidebar is a tree of folders**: it is open at the start, and `b` closes it. Each of PLACES opens in it and so does every folder below, and the one the
  active pane is in is marked. An arrow opens, a name goes there; `Tab` gives it the keys. ⚠ A link to a folder is not in it.
  **VOLUMES** lists each mounted filesystem below, over a capacity bar, on agnos `mountlist`#104 and `statfs`#103.
- **The middle mouse button marks the row under the pointer (0.9.5)** — the same thing `Space` does,
  aimed with the mouse instead of the cursor. It is an *alias* of that key, not a verb of its own.
  ⛔ It is deliberately the safest gesture on the table: X11 numbers buttons 1/2/3 as
  left/**middle**/right, so an operator with X11 muscle memory aims middle where crab's **right**
  lives — and right opens a menu with `Delete` in it. A mark is self-inverse, touches nothing on
  disk, and costs one more press to undo.
  ⚠ Middle also **dismisses** an open popup or a revealed menu bar, and has since 0.8.5 — this
  section previously said the button did nothing, which was never true. It is still refused on a
  popup row, a bar cell, the door, the A/B strip and the sidebar: every surface where the thing
  underneath is a verb. Right-click opens the context menu over the row under the pointer (0.8.5; it
  arrives as a right-click only on aethersafha ≥ 0.16.24 — older compositors forward every button as
  left). **Measured on QEMU, 2026-09-14**: button 3 reaches crab, the first time it has been observed
  anywhere in this stack.
- **A popup's highlight follows the pointer (0.9.5).** Hovering a context-menu or menu-bar row moves
  the selection, so the mouse and `Enter` agree about what is selected. ⚠ It does not engage until
  the pointer has *moved* — the popup is placed at the pointer and may be flipped above it, so the
  cursor that opened the menu can be sitting over a row nobody aimed at. Sweeping off the popup
  restores whatever the menu opened on, rather than leaving `Enter` armed on the last row crossed.
- **The compositor's chrome keys are Ctrl chords (aethersafha ≥ 0.16.25): Ctrl+Q quits the desktop,
  Ctrl+Tab cycles windows, Ctrl+F4–F10 close/maximize/minimize/move.** On an OLDER compositor bare
  Esc/Tab/F4–F10 were claimed and `Esc` ended the desktop — measured on QEMU 2026-09-13, fixed the
  same day. `u` refreshes (F5 was claimed at the time it was chosen).
- **A copy onto an existing name asks**: `r` replace · `s` skip · `k` keep both · `Esc` stop, and `a`
  arms an *all* for the rest of the operation. Folders of the same name merge; only files ask.
- **`crab --help` lists the keys**, `crab --about` introduces Bueller, and an unknown flag says which
  one it did not know. **`crab --version`** (also `-V`, 0.12.0) prints the number the build took from
  `VERSION`.
- **`Go` on the menu bar needs a window tall enough for its rows** — all of them fit in the one crab opens, and six at 380×220 — and is
  refused out loud when they do not. The sidebar has the same places and volumes at any height.
- **No column sorting from the headers.** The headers are labels, not buttons — `s` cycles the sort
  mode. Clicking a header does nothing, deliberately: it is not wired, rather than wired and silent.
- **A pane shows at most 1024 entries**, a compile-time ceiling. Beyond it the listing is truncated —
  but crab says by how much (`showing 1024 of 1200`), because it keeps reading the directory past
  its own buffer and counts what it did not store.
- ~~**Text is a bitmap font, not proportional.**~~ **CLOSED at 0.9.0** — crab reads in Liberation
  Sans from the kernel's own `/fonts/default.ttf` through `rekha`, and every width it computes is
  derived from the face. The bitmap path remains as the fallback when no face loads.
- **Of the AI arc, only duplicate detection exists — `Shift+D` (0.10.0), which needs no daimon.** No
  index, no tags, no semantic find. `cyrius.cyml` carries `[deps.daimon]` (2.6.0), and daimon offers
  all three over HTTP; what is missing is something on agnos that starts its index, caller
  authentication in daimon, and a client in crab.
  ⛔ **Declared, not linked**: daimon is a binary with no `dist/`, so crab will reach it over its HTTP
  API rather than folding an agent orchestrator into a file manager. ⚠ And crab runs without it —
  the index is an enrichment, not a precondition. (Roadmap M7–M8.)

Roadmap **Priority 1 — ship before beta** (agnosticos
`docs/development/planning/roadmap.md` § File Manager). Retires the third-party
interim (`yazi` TUI + Thunar GTK) that was never a first-party project. The eight milestones from
here to 1.0 are sequenced in [`docs/development/roadmap.md`](docs/development/roadmap.md).

## Build

```sh
cyrius deps                                          # resolve stdlib + sibling deps
cyrius build src/main.cyr build/crab                 # compile for the host
cyrius build --agnos src/main.cyr build/crab_agnos   # for AGNOS — the real target
cyrius test                                          # runs tests/*.tcyr
```

```sh
crab /usr/local /home            # start the panes where you want them; defaults are /bin and /
```

⚠ **A start path must be absolute and must fit `CRAB_PATH_MAX`.** One that is not is **refused and
said so on the console**, and the default is used — it is never silently substituted, because an
empty pane with no message reads as a broken filesystem rather than a rejected argument.
⚠ **On the AGNOS desktop the defaults are what you get**: the compositor spawns crab through the
launcher with a path and no arguments.

⚠ **The host build is the convenience target, not the product.** Every `#ifdef CYRIUS_TARGET_AGNOS`
region — the whole event loop included — is uncompiled without `--agnos`, and no host test can see
it.

## License

AGPL-3.0-only
