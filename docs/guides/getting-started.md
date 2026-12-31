# Getting started with crab

## Build

```sh
cyrius deps                              # resolve dependencies
cyrius build src/main.cyr build/crab    # compile
cyrius test                              # runs tests/*.tcyr
```

## Layout

- `src/main.cyr` — entry point. It ends in a bare `_entry();`, which calls `main` and exits through `SYS_EXIT`.
- `tests/crab.tcyr` — **the suite**: the renderer, the views, the keys and the parsers.
- `tests/hardening.tcyr` — the write layer against real files, and what the P(-1) audit found.
- `tests/window.tcyr` — the window: crab's side of a real setu connection, with the test as the desktop.
- `tests/folders.tcyr` — the tree of folders in the sidebar, over real folders it makes in `build/ft`.
- `tests/toolbar.tcyr` — the bar above the panes, back and forward, and the path as steps.
- `tests/status.tcyr` — a pane's header, the counts along the bottom, and the pictures before the names.
- `tests/find.tcyr` — find by name, over real folders it makes in `build/find`.
- `tests/accent.tcyr` — the accent is only where the keys go, and marked files, on the pixels of the render.
- `src/render_test.cyr` — the pixel assertions. `cyrius test` does not run it; `.github/workflows/ci.yml` does.
- `tests/crab.bcyr` — benchmarks (`cyrius bench`).
- `tests/crab.fcyr` — fuzz harness (`cyrius fuzz`).

## Adding a feature

1. Edit `src/main.cyr` (or add a new module and `include` it).
2. Add a test case to one of the suites in `tests/`.
3. Run `cyrius test`.
4. Bump `VERSION` and add a CHANGELOG entry before tagging.

See [`../adr/template.md`](../adr/template.md) when a non-trivial design choice deserves an ADR.
