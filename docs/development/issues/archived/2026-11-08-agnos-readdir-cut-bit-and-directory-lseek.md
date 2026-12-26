# agnos 1.57.18: `readdir#81` / `readdir_at#101` byte 63 grows a "cut" bit, and `lseek#58` repositions a directory fd

**Status:** ✅ **CLOSED in crab 0.12.0 (2026-12-26).** The tree walk is on `getdents#29` and `lseek#58` (ask 2), and
`crab_krecs_widen` and the `CRAB_KREC_*` constants are gone with `#101`, so no byte 63 is left to mask (ask 1). Ask 3 is
answered differently: with no directory position crab does not go back to `#101`, whose cut names were the defect. It lists
what one read holds, will not copy a folder that needs more, and never leaves a short copy marked done.
**Original status:** 🟡 OPEN — filed by agnos (2026-11-08) for the agnos **1.57.18** cut, which answers crab's own filing
(`agnos/docs/development/issues/2026-11-08-readdir-cuts-a-long-name-and-says-nothing.md`; crab's copy:
`2026-11-08-agnos-readdir-cuts-long-names.md`). Both changes are live from agnos `1.57.18`; do not depend on them before
that tag.
**Affects:** crab **0.11.4** — `crab_krecs_widen` (src/app.cyr:2392) and every reader of `CRAB_REC_TYPE` that tests
`== 1` / `!= 1` on a record that came from `#81` / `#101` (src/app.cyr:1212-1213, :2744, :4687; src/ui.cyr:3395), and
the tree walk `crab_walk_readdir`.
**Severity:** **Medium.** A cut directory reads as a file in the tree walk until crab masks the byte (it would not be
descended, so a folder copy or delete would treat it as a leaf). Nothing else changes for a name of <= 62 bytes.

## What changed in agnos 1.57.18 (ABI `docs/development/agnos-userland-abi.md` § 4.2.1 and the #29 / #58 / #81 / #101 rows)

1. **Byte 63 of a 64-byte `#81` / `#101` record is a FLAGS byte**: bit 0 `RD_DIR` (1) — a directory, as before ·
   bit 1 `RD_CUT` (2) — the name was **longer than 62 bytes and was cut** · bits 2-7 zero. A cut directory is `3`.
   The cut now ends on a UTF-8 character boundary (59..62 bytes), so the kept bytes are valid UTF-8. A name of exactly
   62 bytes is whole and has `RD_CUT` clear. **A cut name is not a usable path.**
2. **`lseek#58` accepts an `AO_DIRECTORY` fd** (ext2 and ZFS): `lseek(fd, 0, SEEK_CUR)` returns an opaque cookie (the
   fd's position), `lseek(fd, cookie, SEEK_SET)` restores it — after a `close` and a fresh `open` of the same directory
   too. `SEEK_END` and a negative result are -1. A forged or stale cookie is validated by the kernel (ext2 snaps it to
   the next record boundary, ZFS resumes at the next genuine entry): it can skip entries, never list a garbage name.
3. **`getdents#29` with a buffer too small for the next record answers -1** with the position unchanged (ext2 answered
   0, "end of directory", before). 264 bytes always hold one record.
4. `readlink#70` copies at most `buflen` bytes and returns the count (it was -1 for a longer target).

## The ask

1. **Mask byte 63.** In `crab_krecs_widen`, pass `load8(kr + CRAB_KREC_TYPE) & 1` as the kind (and, if crab keeps
   `#101` anywhere, treat `& 2` as "this row's name is not the file's name": never act on it).
2. **Move the tree walk to `getdents#29`** — the third ask of crab's filing, now possible: open the directory
   `AO_DIRECTORY`, `lseek(fd, saved, SEEK_SET)`, read one batch, `saved = lseek(fd, 0, SEEK_CUR)`, `close`, then descend
   with no fd held. `crab_krecs_widen` and the `CRAB_KREC_*` constants can then go, as crab's copy says.
3. Guard on the kernel: on agnos before 1.57.18 `lseek` on a directory fd is -1 — keep the `#101` walk as the fallback
   when the first `lseek(fd, 0, SEEK_CUR)` answers -1, rather than rendering a short tree.

## Self-proving repro (what agnos's own gate runs: `scripts/smoke/fs-listing-smoke.sh`, `tests/readdir/rdlong.cyr`)

```
# in a directory holding  a x 70  and  a x 62  (and a 70-byte DIRECTORY g x 70):
n = sys_readdir("/ln", &recs, 64);
# record of a x 70:  name = a x 62, NUL at 62, byte 63 == 2      (RD_CUT)
# record of a x 62:  name = a x 62, NUL at 62, byte 63 == 0
# record of g x 70:  name = g x 62, NUL at 62, byte 63 == 3      (RD_DIR | RD_CUT) — `== 1` says "file"

# resume a walk with no fd held:
ck = 0
loop: fd = open(dir, AO_DIRECTORY); lseek(fd, ck, 0) == ck; n = getdents(fd, buf, 300);
      if (n > 0) ck = lseek(fd, 0, 1); close(fd); if (n <= 0) break; ...
# == one pass with the fd held, entry for entry (agnos measures it on ext2 and on a 3,000-name fat ZAP)
```
