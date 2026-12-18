# Roadmap

NickelInkSync syncs reading progress of sideloaded books between Kobo, Tolino
and KOReader through a KOSync server. Scope and architecture:
[SCOPE.md](SCOPE.md).

Items are grouped by effort vs. value: **quick wins** (ship fast), **high
priority** (highest value, worth the effort), and **low priority (optional)**
(nice-to-have, safe to defer); **long term** collects feasibility checks
for other device families, beyond the current scope. Effort: S = an afternoon, M = a few days,
L = a week or more, including verification.

## Release 0.1.0

Decided by the owner (2026-10-31): version 0.1.0, once D2 and the
translation back into kepubs (PR #55) are done. Assets: the desktop client
for macOS (`.dmg`) and Windows (the app as a ZIP), the CLI for macOS and
Windows as ZIPs of their own, and `SHA256SUMS`; plus the device package for the
Tolino and the Kobo (`Kobo.tgz` and `.adds/NickelInkSync/` with the ARM
build; `KoboRoot.tgz` as well for Kobo 4.x), marked experimental.
Changed on 2026-11-01: the on-device client (C0–C10) is part of 0.1.0,
and so is full Kobo 4.x support (reading, USB write-back, the Qt5
plugin), tested on a Kobo Libra 2 with 4.38.23852. No Linux yet: the AppImage (E8) follows in the
release after. The Kindle stays in 0.1.0 (reading, sending), marked
experimental; no further Kindle work or test before 0.1.0, and sending the
Kindle copy, reading over MTP and the rest of L1 waited until the Kobo and
the Tolino are stable (lifted for reading over MTP on 2026-11-08, see 0.2.0). A kepub syncs only through a valid mapping, under
the MD5 of the mapped EPUB, never under its own checksum (PRs #55, #60);
on the device the mappings come with `device prepare` (C3, PR #67), and
without it the device sends nothing, the Tolino included (to say in the
release notes). The same holds for the Kindle (mapped KFX only). Release notes in English,
then German. A workflow builds the assets on a `v*` tag and
drafts the release; only the owner tags and publishes.

Changed on 2026-11-07: 0.1.0 is cut earlier, **without C5, C6 and C7**
(the conflict dialog, the plugin's own screens, the Tolino alignment); they
move to 0.1.1. The owner wants an overview and no faulty plugin. 0.1.0
holds the desktop client and CLI (macOS, Windows) and the plugin for Kobo
6.0, Kobo 4.x and Tolino, all experimental, plus the Kindle, experimental.
The plugin shows no dialog on a conflict: the book stays as it is, nothing
is sent, a message and a log line say so, and the conflict is settled on
the computer. Supported and tested are only Kobo 6.0.279225, Kobo
4.38.23852 and Tolino 5.18.279364. Release gates: a Tolino retest with the
current `main`, the Kobalt guard and the "Gerät nicht vorbereitet" message
on the Libra 2 (the Clara BW in short), a trial run of the release
workflow, release notes, and the tag (owner only). The checklist is in
[TODO.md](TODO.md#freigabe-checkliste-010).

## Release 0.1.1

C5 (the conflict dialog, PR #80), C6 (the plugin's own screens: pending
list, "sync now", mapping on the device; PR #102) and C7 (the Tolino on the
same write path as the Kobo; PR #105), moved here from 0.1.0 on 2026-11-07.
All three are merged (state of 2026-11-30). **Only C5 was tested on a device**
(Kobo Clara BW 6.0.279225 and Libra 2 4.38.23852); C6 and C7 are built and
were checked in the Nickel VM, in fixtures and in code, not on any device.
**Tagged and published on 2026-12-18:** `v0.1.1` on `414f54c` (the merge of PR #111), the
release workflow built all assets, and the release is published and marked as the
latest one. The owner will still test the Tolino Shine Color, and
the Kobo tests for C6 stay open until the owner has access to Kobo devices
again; the release notes say plainly that C6 and C7 were not tested on a
device. The Kobo and Tolino plugin is not
under active development since 2026-11-30 (the owner's decision, after
[Kobalt](https://kobalt.nicoverbruggen.be/) grew into a full reader for these
devices); the focus is the Kindle part of the desktop app, and the owner has
not yet decided when stages M3 and M4 of 0.2.0 resume. A tag is set only
on the owner's explicit word.

## Release 0.2.0

Three things, decided by the owner on 2026-11-08 (0.1.0 was about to be
tagged; C5 to C7 stay in 0.1.1). Details, status boxes and device tests are in
[TODO.md](TODO.md#release-020).

1. **Read a Kindle over MTP** (macOS and Windows, read only, no jailbreak).
   *Status 2026-11-08: the spike (stages M1 on macOS and M2 on Windows)
   passed on a Kindle Basic 2026; the owner stopped it there and goes on with
   0.1.1. Stages M3 (client, cache limit) and M4 (licence files) are paused.
   The code stays behind the Cargo feature `mtp`.*
   Today the CLI reads only a copy made by hand with OpenMTP. This lifts the
   earlier "Kindle waits until Kobo and Tolino are stable" for 0.2.0. A
   feasibility study with a licence check and a staged plan is in
   `docs/kindle-mtp-feasibility.md`.
2. **Bundle kepubify 5.0** (v5.0.0, MIT, released 2026-11-08; 0.1.0 keeps
   4.0.4). Its output can differ from v4 (koboSpan numbering, whitespace), so
   the position translation is checked against v5 output in CI first;
   plus the minimum macOS of the v5 binaries, converting a book twice
   (v4 kepub already on the device) and a test on the Clara BW.
3. **Desktop client: usability and accessibility quick wins**, based on the
   review against DIN EN ISO 9241 in `docs/usability-requirements.md`
   (PR #79): keyboard and focus, labelled fields, contrast, zoom, help, a
   first-run checklist, tooltips and notices, in three stages that touch
   different parts of `gui/src/app.rs`. Larger items (undo and cancel,
   understandable errors, menu shortcuts) only if time allows. Accessibility
   to WCAG 2.2 level AA (decided 2026-11-02; EN 301 549 V4.1.1 builds on it)
   stays the goal for 1.0.0, carried over to desktop software through
   WCAG2ICT and EN 301 549 chapter 11, on macOS and Windows. Gaps egui cannot
   close yet are worked around, reported upstream and documented; no formal
   conformance statement.

## Release 0.3.0

Wished for by the owner (2026-11-08): **reading progress back to the Kindle**
through the desktop client (today the Kindle is read only and `pull`
refuses). This is a plan, not a decision to build. A **feasibility gate**
comes first, and if it fails the block is dropped without code:

- Does the Kindle accept a write into `documents/` over MTP at all (MTP has
  no in-place overwrite: delete the `.yjf` and create it again)? Does the
  chosen library (`mtp-rs`, WPD on Windows) support it on a Kindle (listed
  as tested for reading only)?
- Does the Kindle take a changed position (`.yjf`, `lpr`) from a single test
  book, also after a restart, keep it once Wi-Fi and Amazon's sync are back
  on, leave the library intact, and can the backup of the book's `.sdr`
  folder be put back? Tried in flight mode first, on the Kindle Basic 2026
  (not jailbroken) before the Paperwhite 11.

If the gate passes: a CLI `pull --write` for the Kindle with a backup and
`confirm`, the reverse translation (XPointer to Kindle position, `pid`) as a
check of its own, then "Get" at the Kindle in the desktop client, marked
experimental, tested by the owner in one bundled session. README and
`SCOPE.md` keep saying "nothing is written to the Kindle" until the gate has
passed. Details and status boxes: [TODO.md](TODO.md#release-030).

## Recently completed

- [x] Kobo client C5, the conflict dialog (PR #80, 2026-11-08): opening a book with both positions asks "take the server's", "keep the device's" or "later" (the CLI takes `--answered`; "later" asks again while the server holds that position). Checked on the Kobo Clara BW (Qt 6, 6.0) and the Libra 2 (Qt 5, 4.38); the Tolino follows with C7. The CLI now drops a chapter's cached pages unless one starts at the place.
- [x] Release 0.1.0 published (2026-11-08): [v0.1.0](https://github.com/dkuester/NickelInkSync/releases/tag/v0.1.0), tag on the merge commit of PR #91, six assets (macOS disk image, Windows ZIP, CLI ZIPs, device package, `SHA256SUMS`)
- [x] Scope fixed: Rust core + CLI (desktop and on-device) plus a NickelHook plugin
- [x] Project renamed to NickelInkSync (GitHub); Codeberg stays as a read-only archive
- [x] Legacy Obsidian export (`inksync.py`, `reading_stats.py`) and its CI removed
- [x] Stale `migrate-to-calibre-plugin` branch deleted (still in the Codeberg archive)
- [x] Placeholder CI job `check` (no device databases, local Markdown links) for the `main` ruleset
- [x] License switched from CC BY-NC 4.0 to MIT
- [x] Book identity for the first version: same file on every device, KOReader binary hash
- [x] Kobo 4.46 database checked (Clara BW): kepub position format, chapter rows,
      spine index → `DocFragment` mapping
- [x] Tolino 5.18 database checked (Shine Color): plain-EPUB position format
      (`#point(...)`), UUID chapter rows, Adobe point path resolved on two books
- [x] Rust skeleton: crate `nickelinksync` (library + CLI with placeholder
      `status`/`push`/`pull`), `rustfmt`, `clippy`, host tests; CI job `check`
      runs them
- [x] ARM device build: one statically linked `armv7-unknown-linux-musleabihf`
      binary (`cargo-zigbuild`, `just build-device`) for Kobo 4.x and Tolino
      5.x, built and checked under QEMU in CI job `check`, uploaded as an
      artifact; `--version` verified on Clara BW (4.46) and Shine Color (5.18)
- [x] Test data: anonymized SQL fixtures from the Clara BW (4.46) and Shine Color
      (5.18) databases and placeholder EPUBs with the structure of the three
      reference books (`tests/fixtures/`, generated by `tools/`), reviewed by
      the owner; showed that Tolino chapter rows are ToC entries, not spine items
- [x] Placeholder EPUBs read on Clara BW, Shine Color and KOReader: plain EPUB on
      Kobo 4.46 stores `#point(...)` like 5.18; the Tolino reads a kepub as
      plain EPUB; KOReader `metadata.epub.lua` with partial MD5, XPointer and
      CFI; Kobo span and Adobe point matched to KOReader's XPointer at a chapter
      start (`tests/fixtures/koreader/`)
- [x] Probe book Book P highlighted on Clara BW, Shine Color and KOReader:
      offset rules for Kobo spans, Adobe points and KOReader XPointer/CFI
- [x] Document hash: KOReader partial MD5 (first sample at offset 0, not
      256), equal to KOReader's value for all seven EPUB fixtures
- [x] `status --device`: lists the sideloaded books of a mounted device with
      model, firmware, hash and stored position, without writing to it
- [x] Position translation device → KOReader: OPF spine, kepub span and
      Adobe point (both firmware lines) to a full XPointer; all 48 probe
      highlights give exactly KOReader's XPointer; `status` shows it
- [x] KOSync client (`users/auth`, progress GET/PUT, `rustls`, static ARM
      build unchanged) and a configuration file; `push` (newest wins, never
      overwrites a newer server position without `--force`), `status` with
      the server position, `pull` as a dry run; tested against a local mock
      server
- [x] First real push against kosync.eu from the Tolino Shine Color: KOReader
      opens the long probe book Book R on the page with the pushed position
      (mid-chapter), so the forward translation holds in practice
- [x] Confirmation setting `confirm = never | backwards | always` (default
      `backwards`) for `push` and `pull`: "backwards" is judged by the place
      in the book, not by time, because Nickel sets `DateLastRead` on
      opening; terminal prompt, nothing overwritten without a terminal
- [x] Kindle ↔ KOSync feasibility check (Paperwhite 11, firmware 5.19.2,
      Send-to-Kindle): DRM-free KFX, position `lpr` in the `.sdr/….yjf`
      over USB as KFX `eid` + offset, character-exact in code points like
      KOReader's XPointer (except leading whitespace, inline elements,
      comments; CDATA text is lost in the conversion); no link from the KFX
      to the EPUB's hash ([SCOPE.md](SCOPE.md#kindle-feasibility-check-outside-scope))
- [x] Position translation back to the Tolino: KOReader XPointer → Adobe
      point; every Tolino highlight in Book P and Book Q and the Book R
      positions round-trip unchanged, and KOReader's highlights map to
      exactly the Tolino's points; `pull` shows the device position
- [x] Kindle positions read and translated (library only): own Ion and
      KRDS readers, `lpr`/`fpr`/page history/highlights from the `.yjf`
      and `.yjr`, KFX text and position maps (every stored `pid` matches);
      KFX `eid` + offset → KOReader XPointer by aligning the KFX blocks
      with the EPUB's block elements; every Book P/Q highlight start and
      the Book R positions give KOReader's XPointer, only the CDATA case
      (q5w04) is marked not exact

- [x] Plugin for the Tolino Shine Color (Qt6, `Kobo.tgz`): opening a
      sideloaded book pulls the KOSync position and writes it into the
      book's row just before Nickel opens it (one backup a day), leaving
      the book pushes it; Wi-Fi switched on silently; no push for a book
      that was not brought in line. Verified on the device with Book R and
      KOReader in both directions. The renderer is TENG; changing Nickel's
      memory or `goToBookmark` did not move it
      ([docs/nickel-5.18-symbols.md](docs/nickel-5.18-symbols.md))
- [x] Manual book mapping in the CLI (D1, PRs #28, #31, #32, #33): a book on
      a device (kepub, an EPUB with another checksum, a Kindle KFX) linked to
      its original EPUB (`mappings.json` in the data directory, keyed by the
      device file's checksum or the Kindle `content_id`), `map add|list|
      suggest|remove` with a library of originals (Calibre `metadata.db`
      read-only, or a folder) and readable scores; `status`/`push`/`pull`
      sync under the original's checksum, the position moved by chapter path
      (calibre's split chapters joined) and visible text, with visible
      fallbacks and `position = paragraph` by default; the Kindle read from a
      copy of its books (MTP), store books with DRM skipped. Verified on the
      Kobo 6.0 (calibre kepubs) and the Paperwhite (Send-to-Kindle): KOReader
      opens the same page.
- [x] Reliable take on opening, Tolino plugin (PRs #44, #48): since Kobo
      6.0 and Tolino 5.18.279364 Nickel opens a book from its persistent
      cache of rendered pages (`CachePersistence*` tables) and, with no
      cached page at the written place, at the chapter's first cached page.
      The CLI now drops that chapter's cached pages when it writes, over USB
      (ejecting is enough, checked in the Kobo VM) and live through the plugin, and folds in
      the `-wal` files Tolino 5.18.279364 leaves on the USB partition.
      Device test on the Tolino 5.18.279364 with Book R: over USB 4 pages
      dropped, after a restart it opened at R2-116 for R2-117; through the
      plugin, no restart, 14 pages dropped, opened at R3-66 for R3-67
      ([docs/nickel-5.18-symbols.md](docs/nickel-5.18-symbols.md))
- [x] Kobalt guard: with [Kobalt](https://github.com/nicoverbruggen/kobalt)
      installed (it writes positions itself and gets its own KOSync), the
      plugin switches itself off (no write, no push, one message), the CLI
      refuses `--live` and `--write`, and the desktop client blocks "Get";
      sending over USB only warns. Same rule on Kobo and Tolino, in
      `src/kobalt.rs`; override `.adds/NickelInkSync/ignore-kobalt` for tests
- [x] Position translation back into a kepub (Kobo 6.x): KOReader XPointer
      → `#kobo.N.M:offset` (`position::from_xpointer_kepub`), round trip
      with all Kobo kepub highlights of Book P and Book Q and the Book R
      reading positions; `pull --write` writes a mapped kepub on the Kobo.
      A kepub now syncs only through a mapping, under its original EPUB's
      checksum, so the on-device plugin skips kepubs until mappings reach
      the device. Checked on the Clara BW (6.0) on 2026-10-31: kepub and
      EPUB open at KOReader's place after a restart, and back
- [x] Last agreed position and pending list (stage C2 of the on-device
      client, library and CLI, PR #64): `.adds/NickelInkSync/state.json` keeps
      each book's base, shared by the plugin and USB; a side that did not
      move since gives way (Nickel's `DateLastRead` on opening no longer
      counts as reading), and only when both moved do the times and
      `confirm` decide. A failed `push --live` is kept as pending and
      `sync --pending` sends it later, with machine lines for the plugin
      (including both positions of a conflict for the dialog). The
      plugin's `not-in-line.tsv` moves into `state.json`
- [x] Kobo client, stage C0 (Kobo 6.0.279225, in the Nickel VM, PR #66): every
      plugin symbol and Kobalt's write path through Nickel exist in 6.0,
      signatures checked by disassembly, plus a book menu entry and a
      dialog of our own. Writing through Nickel opens the book at the
      written place for kepub and EPUB, but on the first opening after a
      start Nickel's page cache still wins when the chapter start is
      cached; dropping that chapter's pages in the same transaction fixes
      it ([docs/nickel-6.0-symbols.md](docs/nickel-6.0-symbols.md))
- [x] Mappings on the device (stage C3 of the on-device client, library and
      CLI, PR #67): `device prepare` puts a library index, the device's mappings and
      a translation table per mapped book into `.adds/NickelInkSync/`
      (never an EPUB), and takes mappings made or removed on the device
      over into the desktop's store. On the device a mapped kepub or EPUB
      syncs under its original's checksum, the sent paragraph start the
      same as on the desktop; without the index nothing is sent
      (`NICKELINKSYNC_NO_INDEX`), and only originals and mapped books are.
      Checked on the Clara BW (6.0) on 2026-11-01: a Calibre kepub read on
      the Kobo, its progress opens in KOReader in the original EPUB.
      Replaces N6
- [x] Kobo client, stage C9 (Kobo 4.38.23852, the Libra 2's firmware):
      18 of the plugin's 23 symbols exist unchanged; the rest and
      Kobalt's Qt5 write path, book menu, dialog, toast and Wi-Fi are
      mapped to their 4.x forms by disassembly. The same plugin source
      builds for Qt 5.2.1 in NickelTC (`just plugin-qt5`, `KoboRoot.tgz`),
      loads on 4.x (behaviour in C10); CI checks its symbols against
      a 4.38 reference and builds it
      ([docs/nickel-4.38-symbols.md](docs/nickel-4.38-symbols.md)).
      Replaces N1
- [x] The plugin on the Kobo 6.0 (stage C4 of the on-device client, PR
      #72; checked in the Nickel VM and on the Clara BW on 2026-11-02): one `Kobo.tgz` for
      Kobo and Tolino. On the Kobo the CLI only decides (`pull --live
      --nickel-writes`) and makes the day's backup; the plugin writes the
      position through Nickel's own transaction as Kobalt does and drops
      the cached pages that hid the place, then keeps the base in
      `state.json`. A push that cannot reach the server is kept pending
      and sent the next time the server answers; a book opened offline is
      sent only if read on. A conflict is reported and left alone (the
      dialog is C5); without `device prepare` a message says nothing is
      sent. CI checks the plugin's symbols against 5.18 and 6.0.
      Replaces N2

## Quick wins

- **License** (S): replace CC BY-NC 4.0 with a software license. Why: CC
  discourages its licenses for code, and BY-NC is not GPL-compatible, which
  blocks reuse of KOReader code and redistribution alongside it. If code from
  BookOrbit's position converter is ever ported, the project has to be AGPL-3.0.

## High priority

Order: everything the Tolino Shine Color (5.18) can test on its own comes
first (reverse translation for plain EPUB, USB write-back, Qt6 symbols and
plugin). **Now, before anything else: the desktop client with a graphical UI**
(the manual book mapping in the CLI is done, see "Recently completed").
Maintenance and bug fixes may be slotted in at any time. Release 0.1.0
brings the desktop client, the kepub reverse translation and the
**on-device client** for the Kobo and the Tolino
(mappings on the device, a base position and a pending list, plugin,
dialog), planned in stages C0–C10 ([TODO.md](TODO.md)). The reference
Clara BW updated itself to firmware **6.0.279225** on 2026-10-28 (Qt6,
like the Tolino). Since 2026-11-01 there is a 4.x device again, a **Kobo
Libra 2 on 4.38.23852** (Qt5): Kobo 4.x is fully supported in 0.1.0,
reading and USB write-back (C8) and the plugin as a Qt5 build (C9, C10).

- **Desktop client with a graphical UI** (L): right after the CLI
  mapping, on the same library: devices and books, creating mappings,
  starting a sync. egui/eframe (pure Rust, MIT/Apache, no WebView), one
  code base: macOS first (`.app` in a `.dmg`), then Windows (`.exe`),
  Linux optional as an AppImage built on an old glibc baseline so it runs
  on as many distributions and versions as possible. Builds are unsigned
  at first (Gatekeeper and SmartScreen warn on first start). First
  version: Tolino and Kobo (read, write back), Kindle read-only; push/pull
  per button with the `confirm` prompt; mapping suggestions by title and
  author (Kindle: `content_id`) to confirm, unmapped books listed apart;
  EPUBs from a configurable Calibre library (read-only); copying books from
  it to a Tolino or Kobo, on a Kobo optionally converted with kepubify
  (MIT), which creates the mapping kepub ↔ source EPUB automatically;
  settings dialog with the password in the system keychain; configuration
  and mappings shared with the CLI; German and English; side-by-side device
  view, restoring the database backup, sync history, release notice.
  kepubify is bundled (one binary per platform, a pinned and
  checksum-verified release, with its MIT notice). Nine stages (E0–E8 in
  [TODO.md](TODO.md)), the GUI as a second package in a Cargo workspace
  so the device build stays without it. Done: E0, the sync run (device,
  server, one step per book with the `confirm` question as data) moved
  from the CLI into the library (`session`), CLI output unchanged; E1, a
  read-only window (`gui/`, eframe) that finds connected devices and lists
  their books by how they sync; E2, mapping a book in the window
  (suggestions with their scores, or an EPUB chosen by hand; change and
  remove), on the mapping code moved from the CLI into the library; E3a,
  the sync history (`history.jsonl`, written by the CLI and the window);
  E3b, the server's position for each book and sending per book or all,
  with the `confirm` questions in a dialog, and a history window; E3c,
  taking the server's position into a Tolino per book or all (after a
  backup of the database, the same dialog for `confirm`); the overview of
  all connected devices side by side, one column per device (O5); E4,
  the settings dialog on `config.ini` (edited line by line, with a backup)
  and the key in the system keychain on macOS and Windows, which the CLI
  reads too; E5a, copying books of the library to a Kobo or Tolino
  without overwriting anything, on a Kobo optionally as kepubs (kepubify)
  mapped to their EPUB; E5b, putting a backup of the device database back
  (`restore` in the CLI and a dialog), only onto the device it came from
  and the same database version; E6a, the macOS package (universal app in
  a `.dmg` with kepubify, the CLI as a ZIP, built by
  `packaging/macos/package.sh` and the CI job `package-macos`); E6b, the
  About window with the licences and a once-a-day notice of a newer
  release (GitHub, can be switched off); E7, Windows (config in
  `%APPDATA%`, data in `%LOCALAPPDATA%`, the key in the Credential
  Manager, the icon in the exe, the app and the CLI as ZIPs from the CI
  job `windows`); the release workflow (a `v*` tag builds all release
  files, `SHA256SUMS` and drafts the release with English and German
  notes).

- **Read-only device database layer** (S–M): reading the books and their
  positions is done (`status --device`); still to do: resolve
  chapters through the OPF spine and the href in `ChapterIDBookmarked`, not
  the chapter `ContentID` format. `BookID` + `VolumeIndex` only as a
  cross-check on the Kobo: Tolino chapter rows are ToC entries, so their
  `VolumeIndex` is a ToC index, not a spine index. Fixtures: the Clara BW
  and Shine Color databases in `tests/fixtures/db/`.
- **Position translation, back to the Kobo** (S–M, stage C1 of the
  on-device client): KOReader XPointer → Kobo span with offset (kepub) is
  done and checked on 6.0 (see "Recently completed"); Kobo 4.x (the
  Adobe point that joins text, the span without an offset) is done
  against the 4.46 fixtures (stage C8), the device test on the Libra 2
  (4.38) is open. Back to the Tolino is done.
- **USB write-back on the Kobo** (S–M): `pull --write` works on the
  Tolino and for EPUBs on the Kobo 6.0; into a mapped kepub it writes the
  span with offset (see "Recently completed"), checked on the Clara BW. The desktop client's "Get" and "Get all" take mapped
  kepubs too. On Kobo 4.x (C8) both write the 4.x point and the span
  without offset; to be checked on the Libra 2.
- **Messages in the plugin** (S): each outcome of opening and
  leaving a book as one of Nickel's toasts, chosen by `notify` in
  `config.ini` (`all`, `errors`, `none`). Verified on the Tolino, also
  opening within the chapter last read. Still to do: English texts (the
  plugin logs `QLocale()`, `de_DE` so far).
- **On-device client for the Kobo 6.0 and the Tolino** (L, release
  0.1.0, experimental; C5–C7 move to 0.1.1): one plugin for both devices, plus a Qt5 build
  (`KoboRoot.tgz`) for Kobo 4.x (C9, C10); stages C0–C4 are done (PRs
  #66, #55, #64, #67, #72), and so are C9 (the Qt5 symbols on 4.38.23852
  and a Qt5 build) and C10 (the Qt5 build behaves as C4 on Kobo 4.x;
  device test on the Libra 2 pending); the conflict dialog (C5), the
  plugin's own screens (C6) and the Tolino (C7) follow in 0.1.1. Like today's plugin
  it stays idle while Kobalt is installed (N7). Opening a book takes a
  newer server position, written through Nickel itself as Kobalt (MIT)
  does (`VolumeManager::updateBookmark`/`updateFields` in Nickel's
  transaction, which keeps Nickel's book cache in step), dropping the
  target chapter's cached pages in the same transaction as the CLI does
  (stage C0: Nickel's page cache still decides where a book opens);
  leaving it sends the position. Each book keeps the position last agreed with the server
  (a base): a side unchanged since then gives way, so Nickel's
  `DateLastRead` on opening no longer counts as reading; when both
  changed, a dialog shows both positions to choose from. A book read
  without Wi-Fi, or whose push failed, is kept on a pending list and sent
  once Wi-Fi is back (done in C4). Mapped books (kepub preferred, plain EPUB
  supported) sync under the original's checksum through a library index
  and per-book translation tables that the desktop puts on the device;
  original EPUBs never go onto the device, and without the index nothing
  is sent. The same mappings in the CLI, the GUI and on the device. An own
  Qt dialog (pending books, "sync now", mapping a book on the device),
  opened from a NickelMenu entry (on 6.0 only NickelMenu's experimental
  Qt6 fork) and the book menu. Replaces the earlier items for the Kobo
  plugin (N2) and book mappings on the device (N6).
- **Store and cloud books without DRM** (S–M): downloaded Tolino store
  books without encryption sit in `.kobo/kepub/<ContentID>` and store
  positions like sideloaded EPUBs, but only sideloaded books sync so far.
  Sync them through a mapping keyed by `ContentID` (the store adds
  `cdp.info` to the file), skip books with DRM (detected by encrypted
  text, `rights.xml`, LCP or Kobo store keys), push first; write-back only
  after checking the store's own cloud sync. After the desktop client.

## Low priority (optional)

- **Settings dialog on the device *(optional)*** (M): server, user and
  device name in Nickel instead of editing `config.ini`.
- **Sync status in the book menu *(optional)*** (M): "last synced from
  <device>, <time>"; "sync now" comes with the on-device client.
- **Multi-device conflict view on the desktop *(optional)*** (S): `status`
  lists every device's position for a book side by side.

## Long term

Feasibility checks (each ends in a yes/no and a sketch, not in code) and
what follows from a positive one. Both families are outside the current scope (Nickel devices only, see
[SCOPE.md](SCOPE.md)).

- **Kindle ↔ KOSync** (M): reading `lpr` and pushing it through the book
  mapping is done (D1 stage 4). Open: reading a Kindle directly over MTP
  (recent Kindles offer nothing else; the CLI reads a copy so far; planned for
  0.2.0, see `docs/kindle-mtp-feasibility.md`), and
  writing back, which is unchecked (`cc.db` and Amazon's own sync also
  hold the position).
  Users are assumed to have no jailbreak: the base feature set is the
  desktop CLI over USB; a jailbroken Kindle only adds to it (`cc.db`, sync
  without a cable through an on-device daemon).
- **PocketBook ↔ KOSync: feasibility check** (M): same question for the
  stock PocketBook reader. Why: PocketBook readers are common in Europe and
  open plain EPUBs, so the same file can be used on every device. To check:
  where the reader stores positions (reportedly an SQLite database on the
  device), in which format, whether it is reachable over USB, and whether
  writing it back is picked up. Blocker: a PocketBook device.
