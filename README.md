<div align="center">

# NickelInkSync

**Sync the reading progress of sideloaded ebooks between Kobo, Tolino and KOReader.**

### Optional UUID kepubs on Kobo

The Libra Colour (4.46.23852, contributor tested) stores Calibre-Web
Automated downloads and Kobo Store purchases under the same kind of ID.
By default NickelInkSync ignores both. For a DRM-free book you supplied,
find its UUID in the CWA library and check that `.kobo/kepub/<UUID>` exists
on the Kobo. Create an empty file named exactly that UUID in
`.adds/NickelInkSync/uuid-kepubs/` on the device. Create the directory
if needed. Remove the marker to opt out. Only mark your own downloads.
The marker cannot verify origin or remove DRM. Map the original EPUB and
prepare the device as usual. Books under `file:///mnt/onboard/` need no marker.

### Optional automatic mapping for Calibre-Web Automated

If Nickel already syncs to your trusted CWA server over HTTPS, create
an empty `.adds/NickelInkSync/cwa-auto-map` file once. On a live lookup
of an unmarked UUID, the helper asks that server for metadata using the
token in Kobo eReader.conf. This may send a purchased book's UUID to
your server too. Leave this option off if you do not want that.

The helper only accepts download paths under the same token endpoint
(`download/<number>/kepub` or `download/<number>/epub`). It requests the
EPUB, caches it under `.adds/NickelInkSync/originals/`, builds the table,
and creates the book marker. The first open needs Wi-Fi and can take
longer. A failed lookup leaves the book unmarked. Removing
`cwa-auto-map` stops automatic lookups. Existing markers and cached
EPUBs remain. Remove the individual markers too to stop syncing them.

[Scope](SCOPE.md) · [Roadmap](ROADMAP.md) · [Deutsch](README.de.md)

</div>

NickelInkSync keeps your place in a sideloaded book in step across e-readers.
It talks to a [koreader-sync-server](https://github.com/koreader/koreader-sync-server)
(the KOSync protocol), so Kobo, Tolino and KOReader devices can all share
the same progress.

> [!IMPORTANT]
> **Status:** early development. With a USB-mounted Kobo or Tolino,
> `nickelinksync push` sends the reading position of each sideloaded book
> to a KOSync server, `status` shows the device and server positions side by
> side, and `pull` shows what a newer server position would change; on a
> Tolino or Kobo, `pull --write` writes it to the device (experimental, with a
> backup first). The scope and the device-database findings it
> rests on are in [SCOPE.md](SCOPE.md), the next steps are in
> [ROADMAP.md](ROADMAP.md).
>
> **Download:** release 0.1.0 is published, see [Releases](https://github.com/dkuester/NickelInkSync/releases/tag/v0.1.0).

## Project status

*Status as of 2026-11-30.*

- **Kobo and Tolino plugin: implemented, not under active development.**
  The plugin works as described [below](#plugin-for-kobo-and-tolino-experimental),
  but the owner no longer works on it and does not plan further changes for
  now (this may change). It is maintained through external pull requests
  only. If you read on a Kobo or Tolino and want a reader that handles
  progress sync itself, have a look at [Kobalt](https://kobalt.nicoverbruggen.be/),
  which has grown into a full reader for these devices. NickelInkSync stays
  usable next to it (the plugin switches itself off while Kobalt is installed,
  see the plugin section).
- **Desktop app and command line (macOS, Windows): the active focus**, with
  the Kindle part as its main interest. How and in which order the Kindle work
  goes on (reading over MTP, stages M3 and M4) is still the owner's decision.
- **What is tested on a device:** the conflict dialog (C5) on the Kobo Clara
  BW (6.0.279225) and the Kobo Libra 2 (4.38.23852). The plugin's own screens
  (C6: pending list, "sync now", mapping on the device) and the Tolino on
  Nickel's write path (C7) are **merged but not tested on any device**; they
  were only run in the Nickel VM and checked in code and fixtures. On the
  Tolino Shine Color only the behaviour of release 0.1.0 has been tested.
  The Tolino Shine B/W is not a test device.

## Contributing

External pull requests are welcome, also for the Kobo and Tolino plugin
(two are open at the moment).

- Pull requests go against `main`. The CI job `check` must pass.
- Read [SCOPE.md](SCOPE.md) first: it says what the project covers and what
  it does not, and which device findings are verified.
- **The owner does not test Kobo or Tolino changes on a device.** Please name
  your test devices and firmware versions in the pull request, and say what you
  tried and what you did not. A change that is only built or run in the VM
  should say so.
- Bugs and ideas: [Issues](https://github.com/dkuester/NickelInkSync/issues),
  with the device model and firmware version.

## Usage

```sh
nickelinksync status --device /Volumes/KOBOeReader
nickelinksync push --device /Volumes/KOBOeReader
nickelinksync pull --device /Volumes/KOBOeReader
```

| Command | What it does |
|---|---|
| `status` | Lists the sideloaded books with hash, stored position, KOReader XPointer and, if configured, the position on the server. |
| `push` | Sends each book's position to the server. A position the server got after the book was last read on the device is never overwritten; by default it also asks before moving the server back to an earlier place in the book (see `confirm` below). `--force` sends without asking, `--dry-run` only shows what would be sent. `--answered <server time>` (for the plugin's conflict dialog, one book with `--content-id`) sends as `--force` does, but only while the server still holds the position it stored at that time. |
| `pull` | Shows which books have a newer position on the server, how the device would store it and where it would ask first. Only with `--write` is it written to the device (Tolino and Kobo, experimental, see below); `--force` takes the server position without asking; `--answered <server time>` (the plugin's conflict dialog) does so only while the server still holds the position it stored at that time. |
| `sync --pending` | Sends the books whose push failed on the device (no network, a server error), as kept in `.adds/NickelInkSync/state.json`, if they still should be sent (see [The last agreed position](#the-last-agreed-position)). |

All three take `--book <text>` to limit them to books whose title or file
path contains the text, `--config <file>` for another configuration
file and `--library <folder>` for the library of originals (see [Book
mapping](#book-mapping-in-progress)), which decides which books are
synced. The device is only read, never written, except by `pull --write`
(and by the plugin, see below); `push`, `pull --write` and `sync --pending`
also note the position they agreed on with the server in
`.adds/NickelInkSync/state.json`.

### The last agreed position

For each book the device keeps the position it last agreed on with the
server (after a `push`, a `pull --write`, or when both already held the
same), in `.adds/NickelInkSync/state.json`, shared by the plugin and the
CLI over USB. With it, `push` and `pull` look at what moved since:

- only the server moved: the server's position wins, even though the
  device's "last read" is newer (Nickel sets it as soon as you open a
  book);
- only the device moved: the device's position wins, also when it lies
  further back in the book;
- both moved: the newer one wins and `confirm` decides when to ask, as
  without a base (see [Configuration](#configuration)).

`status` shows the base (`base`) and what moved since (`since`). A book
synced for the first time has no base yet and follows the rule without
one. When a push on the device (`push --live`) fails for lack of a network
or because of a server error, the book is kept as pending;
`sync --pending` asks the server again for each such book and sends it if
it still should (`status` shows `pending`). `confirm = always` still asks
whenever the positions differ.

`pull --write` first copies `.kobo/KoboReader.sqlite` to
`~/.local/share/nickelinksync/backups/KoboReader-<UTC time>.sqlite` (or
`backups` in the data directory, see below, or `$NICKELINKSYNC_BACKUP_DIR`),
then sets the position of all books in one transaction. It refuses to
write without `.kobo/version` (not a mounted device) or while a SQLite
rollback journal (`-journal`) lies next to the database. The `-wal` and
`-shm` files that Tolino 5.18.279364 leaves on the USB partition are folded
into the database (the backup then holds their content too). Eject the device before you open
the book. On Kobo 6.0 and Tolino 5.18.279364 Nickel opens a book from its
cache of rendered pages and, when no cached page starts at the written place,
at the first page of that chapter if that page is cached. So the write also
drops the cached pages of that chapter (only of that chapter, and only when
none starts at the place) and says so. Nickel looks these pages up in the
database each time it opens a book, so ejecting is enough; should the book
still open at the start of the chapter, restart the device.

To undo, `nickelinksync restore --device /Volumes/KOBOeReader` lists the
backups of that device, newest first, and `--backup PATH` puts one back:
first a backup of the database as it is, then the old one through SQLite
(so a left-over `-wal` cannot mix with it), then eject and restart the
device. Each backup has a `.device` file next to it naming its device by a
checksum of the serial number; a backup of another device, one from
another database version (a firmware update since) and, while Kobalt is
installed, any backup is refused. Backups from before this list as of an
unknown device. The desktop client does the same with "Restore a
backup …"

### Book mapping (in progress)

The sync server knows a book by a checksum of its file. A kepub on the
Kobo, a differently converted EPUB on the Tolino or a KFX on a Kindle has
another checksum than the original EPUB that KOReader opens. A mapping
links such a book to its original EPUB:

```sh
nickelinksync map suggest --device /Volumes/KOBOeReader --library ~/Calibre\ Library
nickelinksync map add --device /Volumes/KOBOeReader --book "Heat 2" --epub ~/Books/heat-2.epub
nickelinksync map add --device ~/Kindle-copy --book heat-2
nickelinksync map list
nickelinksync map remove 1a2b3c4d
```

| Command | What it does |
|---|---|
| `map suggest` | For each book on the device (or those `--book`/`--content-id` select): already mapped, the same file as one in the library (no mapping needed), or up to three candidates from the library with their score, and the `map add` command for the best one. Stores nothing. |
| `map add` | Maps one book on the device (`--book <text>` or `--content-id`) to the original EPUB given with `--epub` and says how many chapters of the two files match. Without `--epub` it shows the suggestions from the library and asks which one to take (only in a terminal). A file identical to the EPUB needs no mapping and is not stored. Mapping the same device book again replaces the old mapping. |
| `map list` | Shows every mapping and checks its EPUB: a mapping whose EPUB is missing or has changed since is reported as broken. |
| `map remove` | Removes the mapping with this checksum or Kindle `content_id` (or a unique start of it). |

A Kobo or Tolino book is recognized by the checksum of its file, so moving
or renaming it on the device keeps the mapping; a Kindle book by its
`content_id`. Neither the device nor the EPUB is changed.

**Syncing through the mapping.** `status`, `push` and `pull` decide per
book under which checksum it syncs (shown as `sync as`):

| Book | Synced |
|---|---|
| mapped, EPUB unchanged | under the original EPUB's checksum, the position translated (below) |
| mapped, EPUB missing or changed | not at all, until it is mapped again |
| the same file as in the library, or the original EPUB of a mapping | under its own checksum |
| a kepub (`.kepub.epub` or MimeType `application/x-kobo-epub+zip`) that is not mapped | not at all ("not mapped"), library or not: KOReader knows the book only by its original EPUB, so a kepub is never synced under its own checksum |
| none of these, with a library configured | not at all ("not mapped"; `map suggest` helps) |
| no library configured | under its own checksum, as before |

The position is translated between the device file and the original by
chapter (the file's path; calibre's split chapters `ch1_split_000.xhtml`,
`_split_001` … count as `ch1.xhtml`) and by the chapter's visible text
(whitespace and soft hyphens left out). Where something does not match,
the output says so: *found by its text* (the text differs, the position was
found by the 32 characters after it), *chapter start only* (the place in
the chapter was not found), *from the percentage only* (the chapter is not
in the other file, for example calibre's `titlepage.xhtml`). `pull
--write` moves the server position back into a mapped EPUB on the Tolino
the same way, and into a mapped kepub on a Kobo as the span Nickel stores:
`#kobo.N.M:offset` on firmware 6.x, `#kobo.N.M` on 4.x (which stores no
offset, so the book opens at the start of that span, usually a sentence).

**Kindle (experimental).** The Kindle part is the focus of the desktop
app now; how the work goes on is the owner's decision (see [Project
status](#project-status)).
`status` and `push` also read a Kindle's books, for every KFX
that is mapped to its EPUB (`map add`): the last page read (`lpr` in the
`.sdr` folder) is translated into the EPUB and sent under its checksum.
Nothing is written to the Kindle, and `pull` refuses. A recent Kindle
offers only MTP, which a Mac does not mount: copy the `documents` folder,
or only a book's `.kfx` file with its `.sdr` folder, with
[OpenMTP](https://openmtp.ganeshrvel.com/) to a folder and give that as
`--device`. (Experimental, release 0.2.0 in progress: a build with
`cargo build --release --features mtp` has `nickelinksync kindle-copy --to
<folder>`, which does that copy over MTP itself, read only; `--list` shows
what the Kindle offers and copies nothing. The released programs do not have
it yet.) Only books sent with **Send-to-Kindle** can be read; books
bought in the Kindle store are encrypted (DRM) and are skipped. A
jailbreak is not needed.

```sh
nickelinksync map add --device ~/Kindle-copy --book "Good Boy" --library ~/Calibre\ Library
nickelinksync push --device ~/Kindle-copy
```

**Before a device test.** `nickelinksync device check --device /Volumes/KOBOeReader`
looks at a mounted device and writes nothing: model and firmware (and
whether they are among the tested ones), the plugin file and program on
the device (with `--package dist/NickelInkSync`: are they the build you
just made), `config.ini` (server, user, `confirm`, `notify`; never the
password), Kobalt, whether the device is prepared, books waiting to be
sent, and a database left open. Each line is ✓, ! (look at it) or ✗ (fix it
first), with the next step. `just device-check /Volumes/KOBOeReader` also
checks that `dist/` is not older than the sources.

**Mappings on the device.** The plugin on the device has no library
and no original EPUBs, so the computer prepares the device for it:

```sh
nickelinksync device prepare --device /Volumes/KOBOeReader --library ~/Calibre\ Library
```

`device prepare` writes three things into `.adds/NickelInkSync/` on the
Kobo or Tolino, and nothing else on it (never an EPUB):

- `library.json`, the **library index**: title, authors and checksum of
  every original EPUB in the library;
- `mappings.json`, the mappings of the books on this device, the same as
  in `map list`;
- `tables/<checksum>.json`, a **translation table** for each mapped book:
  for each chapter of the original its path, where its paragraphs and
  sentences start and KOReader's path to each text node (no text of the
  book), and where the device file's text differs from the original's.

With them the CLI on the device (`--live`, run by the plugin) syncs a
mapped book under its original's checksum and translates its position as
the computer does with the original EPUB: the paragraph or sentence start
it sends (`position = paragraph` or `sentence`) is the same; with
`position = exact`, and for the server's position on the way back, the
place inside a sentence may be a few characters off ("placed between the
table's anchors"). On the device:

| Book | Synced |
|---|---|
| mapped, with its table | under the original EPUB's checksum, the position translated |
| mapped, table missing (mapped on the device, not prepared since) | not at all ("no-table") |
| a kepub that is not mapped | not at all ("not-mapped") |
| in the index as an original, or the original of a mapping | under its own checksum |
| none of these | not at all ("not-mapped") |
| device not prepared (no `library.json`) | `pull` under its own checksum; **`push` sends nothing** |

Run `device prepare` again after mapping, adding or converting books. A
mapping made or removed on the device (planned in the plugin) is taken
over into `mappings.json` on the computer: the original is found by its
checksum in the library. A kepub that the desktop client copies to a
prepared Kobo gets its table at once. A table is written again only when
the device file or its original changed.

**Library.** The original EPUBs come from a folder given with `--library`
or as `library` in the configuration file. If it holds a Calibre library
(`metadata.db`), titles, authors and EPUB paths come from Calibre's
database, opened read-only as an immutable file; otherwise every `*.epub`
below the folder (not `*.kepub.epub`) is read, with title and authors from
its OPF. NickelInkSync never writes into the library.

**Score.** Suggestions compare the title (word overlap with the EPUB's
title or file name; a Kindle book's title is the name of the file it was
sent as), the authors, and for the best candidates the chapters (spine
items found by path, or KFX sections against spine items): title × 0.7 +
author × 0.3, then 0.8 × that + 0.2 × chapters. Accents and umlauts are
folded, numbers count, so "Volume 1" and "Volume 2" differ. Candidates
below 50 % are not shown; below 80 % the best one is marked "uncertain".

The mappings are kept in `mappings.json` in the data directory
`~/.local/share/nickelinksync/` (or `$XDG_DATA_HOME/nickelinksync`, or
`$NICKELINKSYNC_DATA_DIR`; on Windows `%LOCALAPPDATA%\nickelinksync\`),
shared with the desktop client.

### Desktop client (in progress)

**macOS (11 or later, Apple silicon and Intel):** open
`NickelInkSync-<version>-macos.dmg` and drag NickelInkSync into
Applications. The app is not notarized (no Apple Developer ID), so macOS
blocks it the first time: open it once, then System Settings → Privacy &
Security → "Open Anyway" (since macOS 15 a right-click → "Open" no longer
does it). The CLI comes as `nickelinksync-cli-<version>-macos.zip`; after
unpacking, `xattr -d com.apple.quarantine nickelinksync` lets it run. The
app ships [kepubify](https://github.com/pgaskin/kepubify) (MIT) inside;
its licence is in the app and on the disk image. `packaging/macos/package.sh`
builds both files (CI: job `package-macos`).

**Windows (10 or later, x64):** unpack
`NickelInkSync-<version>-windows-x64.zip` anywhere and start
`NickelInkSync.exe`; `kepubify.exe` stays next to it. The program is not
code-signed, so SmartScreen warns the first time: "More info" → "Run
anyway". The CLI comes as `nickelinksync-cli-<version>-windows-x64.zip`. The
key goes into the Windows Credential Manager, and a Kobo or Tolino is
found by its drive letter. `packaging/windows/package.ps1` builds both
files (CI: job `windows`).

A window for the same work, built on the same library (`gui/`, egui):
`just gui` or `cargo run -p nickelinksync-gui`. It finds a Kobo or
Tolino connected over USB (macOS: `/Volumes`), takes a copy of a
Kindle's books as a folder, and lists the books by how they sync (not
mapped, no reference EPUB, mapped, own checksum) with their position on
the device; without a library it warns that it cannot check which books
KOReader knows. A book is
mapped from there: the library's suggestions with their scores, or an
EPUB chosen by hand; a mapping can be changed or removed. With a server
in `config.ini` it shows the server's position next to the device's and
sends positions per book or all at once; a `confirm` question comes as a
dialog (keep the server's, or send the device's). On a Tolino or Kobo
(a kepub only once it is mapped, and not with Kobalt installed) "Get" and "Get all"
write the server's position into the device database, after a
backup of it in the data directory, as `pull --write` does; a `confirm`
question comes as the same dialog (keep the device's, or take the
server's), and the device is read again afterwards. Eject the device
before you open the book. "History" lists what the CLI and the window
sent and wrote (`history.jsonl` in the data directory). "Prepare device" does what
`device prepare` does, with its progress: the library's index, the mappings
and their translation tables go onto a Kobo or Tolino, so the plugin can
sync there without the computer; until then the window says the device is
not prepared. "Restore a backup …" puts back
one of the device's database backups (as `restore` does). "Add from
library" copies books of the library to `Books/` on a Kobo or Tolino,
never over a file that is there or an EPUB already on the device; on a
Kobo optionally as kepubs made by
[kepubify](https://github.com/pgaskin/kepubify) (looked up in the `PATH`,
Homebrew's folders, `~/go/bin` or `$NICKELINKSYNC_KEPUBIFY`), mapped to
their EPUB at once. "About" shows the version and the licences (with
kepubify's); once a day the window asks GitHub for a newer release and
names it in the top bar, with a link (nothing is downloaded; it can be
switched off in "About"). "Settings" edits
`config.ini` (server, user, device name, `confirm`, `position`, library)
line by line, keeping comments, after a backup (`config.ini.bak`); a
password typed there is kept only as its key in the keychain, and a
password or key found in the file can be moved there. "Overview"
shows all connected devices side by side: one line per book, one column
per device with its position, and the server's. To a Kobo or a
Kindle it writes nothing, only `mappings.json` and the history.
Nothing is synced when a device is connected. German or English after the
system language, switchable. It shares `config.ini` and `mappings.json`
with the CLI; its own settings (language, Kindle folder) are in
`gui.json` in the data directory.

## Configuration

`push` and `pull` need a configuration file, `status` uses it if it exists.
Default location: `~/.config/nickelinksync/config.ini` (or
`$XDG_CONFIG_HOME/nickelinksync/config.ini`, or the path in
`$NICKELINKSYNC_CONFIG`); on Windows `%APPDATA%\nickelinksync\config.ini`.
A `library = ~/…` starts at the home folder (`%USERPROFILE%` on Windows).

```ini
# KOSync server and account
server = https://kosync.eu
user = alice
password = your password
# or, instead of the password, its MD5 hash:
# key = 5ebe2294ecd0e0f08eab7690d2a6ee69

# How the device appears on the server (optional)
# device = Tolino Shine Color
# device_id = 0123456789ABCDEF0123456789ABCDEF

# When to ask before overwriting a position: never, backwards (default), always
# confirm = backwards

# Messages of the plugin on the e-reader: all (default), errors, none
# notify = all

# Folder with the original EPUBs, a Calibre library or any folder (book mapping)
# library = ~/Calibre Library

# Which place push sends: paragraph (default), sentence, exact
# position = paragraph
```

- The password is only read from this file, never from the command line.
  Keep the file private (`chmod 600`); NickelInkSync warns if others can
  read it. When `password` is set, each request also sends it using HTTP
  Basic authentication (base64 encoding does not protect it). With only
  `key`, no Basic credentials are sent. Over `http://`, anyone on the
  network path can read the password; use a trusted network or HTTPS.
- On macOS and Windows the key can live in the system keychain
  (Credential Manager on Windows) instead: without `password` and `key` in
  the file, the CLI looks there (service "NickelInkSync", account
  `<user>@<server>`). The desktop client's settings put it there; the
  device and Linux keep it in the file.
- Without `device`, each e-reader appears under its model name (for example
  "Tolino Shine Color"), with a `device_id` derived from that name. Set both
  only if one configuration should always report the same device.
- `confirm` decides when `push` and `pull` ask "device or server?" instead
  of letting the newer position win:

  | Value | Asks |
  |---|---|
  | `never` | never: the newer position wins |
  | `backwards` (default) | when the position that would be overwritten lies further on in the book than the new one |
  | `always` | whenever the two positions differ |

  "Further on" is decided by the place in the book (chapter, then the
  place in the chapter's text, the percentage only if that does not
  decide), not by time: Nickel marks a book as read the moment you open
  it, so a book you only opened on the e-reader looks newer than the page
  you reached in KOReader. In a terminal you answer `d` (device) or `s`
  (server), Enter skips the book. Without a terminal nothing is overwritten
  and the book is reported. `--force` overwrites without asking. Once a
  book has a [last agreed position](#the-last-agreed-position), the side
  that moved alone wins without asking, and `confirm` only decides when
  both moved (`always` still asks every time).
- `notify` is only read by the plugin on the e-reader (see below): which
  messages it shows on the screen.
- `library` is used by the `map` commands and decides which books
  `status`, `push` and `pull` sync (see [Book
  mapping](#book-mapping-in-progress)). A leading `~/` is your home
  folder. The `map` commands need no server settings: a file with only
  `library` (and `position`) is enough; `status` then shows no server.
- `position` decides which place `push` sends. The device stores where
  its page starts, often mid-sentence, and KOReader opens the page that
  holds that place by its own page layout, so it can be anywhere on the
  page; the start of a paragraph or sentence is easier to find there.

  | Value | Sends |
  |---|---|
  | `paragraph` (default) | the start of the paragraph; if that is more than about half a page (600 characters without spaces) back, the start of the sentence; if that is too, the place itself |
  | `sentence` | the start of the sentence, at most half a page back |
  | `exact` | the place itself, to the character |

  The output says how far it moved ("moved back 103 characters to the
  paragraph start"), and `status` and `confirm` compare with the same
  place, so a book is not reported as newer on the device just because
  of it. `pull` takes the server position as it is.
- Lines starting with `#` or `;` are comments; unknown keys are an error.

## Plugin for Kobo and Tolino (experimental)

On a Kobo with firmware 6.0 (4.x: see below) or a Tolino with firmware 5.18, a
NickelHook plugin syncs without a computer, over Wi-Fi: when you open a
sideloaded book it fetches a newer position from the server and the book
opens there, when you leave the book it sends yours. It calls the same
`nickelinksync` program on the device and follows the same `confirm` rule
and [last agreed position](#the-last-agreed-position).

**What the plugin does and does not do.** The plugin is experimental and is
not under active development (see [Project status](#project-status)). It
was tested on the Kobo Clara BW (firmware 6.0.279225), the Kobo Libra 2
(4.38.23852) and the Tolino Shine Color (5.18.279364); on any other
firmware nobody has checked it. **Not tested on a device** are the plugin's
own screens (pending list, "sync now", mapping on the device; C6) on all
three, and on the Tolino everything that came after release 0.1.0: writing
through Nickel, the conflict dialog and those screens (C7). The conflict
dialog itself was tested on the two Kobos only.

- **A conflict** (a book read on both sides since they last agreed, and
  the server's place lies further back) is asked about before the book
  opens, in one of Nickel's dialogs with both sides (percent, section,
  device, time): "Server übernehmen" opens the book at the server's
  position, "Gerät behalten" sends the device's, "Später" (or closing the
  dialog) leaves both alone and asks again at the next opening. If the
  server changed while the dialog was open, nothing is overwritten. The
  dialog is German only, like the plugin's messages. Without the dialog's
  symbols the book stays as it is and a message and a line in the log say
  so; settle it then on the computer (`pull` / `push`, `--force` to
  decide).
- **The device has to be [prepared](#book-mapping-in-progress)** on the
  computer first (`device prepare`, again after mapping or adding
  books): without it the plugin still fetches, but sends nothing and says
  so ("Gerät nicht vorbereitet"). A kepub without a mapping never syncs.
- **"Sync now" and mapping on the device** are in the plugin's own screen
  (see below). Without it, pending books still go out the next time Wi-Fi
  is up (when you open or leave any book), and books are mapped on the
  computer.
- Before the first use, **back up the device database**
  (`.kobo/KoboReader.sqlite`, copy it away over USB). The plugin and
  `pull --write` keep a backup of their own once a day
  (`nickelinksync restore` lists and puts one back), but a second copy
  costs nothing.

1. Get `NickelInkSync-device` from the latest CI run (or `just package`,
   see [Build](#build)). It holds `Kobo.tgz`, the same for Kobo and
   Tolino, and a `.adds/NickelInkSync/` folder with the program and
   `config.ini.example`.
2. Connect the e-reader over USB. Copy the `NickelInkSync` folder into the
   hidden `.adds/` folder and save `config.ini.example` there as
   `config.ini` with your account (same format as
   [above](#configuration)).
3. Run `nickelinksync device prepare --device <the mounted e-reader>` on
   the computer (again after mapping or adding books).
4. Copy `Kobo.tgz` into the hidden `.kobo/` folder and eject. The
   e-reader installs the plugin and restarts.

A Kobo on firmware **4.x** needs the Qt 5 build instead: `KoboRoot.tgz`
(in the release's device package under `kobo-4.x/`, from CI as
`NickelInkSync-kobo4-KoboRoot`, or `just plugin-qt5`) goes into `.kobo/`
in place of `Kobo.tgz` (each firmware installs only its own file). On 4.x
the plugin does the same as on 6.x. 4.x stores only the span of a kepub
position (`#kobo.N.M`, no place inside it), so a kepub opens at the start
of the sentence the server's position is in.

The log is `.adds/NickelInkSync/NickelInkSync.log`. The plugin switches
Wi-Fi on when it needs it; there is no need for the e-reader's own
"Sync now" (that is the Kobo or Tolino cloud). Opening a book waits at
most about 3 seconds for Wi-Fi (no dialog) and 15 seconds for the server.
To open at the server's position, the plugin puts it into the book's row
in the device database just before Nickel opens the book, while Nickel
runs: on a Kobo and on a Tolino through Nickel's own database functions, as
the reader [Kobalt](https://github.com/nicoverbruggen/kobalt) does (not yet
checked on a Tolino device; with a file `.adds/NickelInkSync/tolino-cli-writes`
a Tolino writes with the `nickelinksync` program as in 0.1.0, without the
dialog). Either way it first keeps one backup of the
database a day in `.adds/NickelInkSync/backups/` (the two newest), and
drops the pages of that chapter Nickel has kept rendered unless one of them
starts at the place (else Nickel would open at the chapter start).

Leaving a book never waits: the push follows when Wi-Fi is up, or after
15 seconds anyway. If it cannot reach the server (no Wi-Fi, a server
error), the book is kept on a **pending list** in `state.json`
("Fortschritt vorgemerkt"), and the plugin sends the list in the
background the next time the server answers, when you open or leave any
book. A book opened without Wi-Fi is sent the same way if you read on in
it; if not, nothing is sent, and since it has not moved since it last
agreed with the server, an older device position never overwrites a newer
one there.

If Nickel does not open a book at the position the plugin wrote, the
plugin notes it in `state.json` (`not_in_line`). Such a book is never
sent, not by the plugin and not by `push` on the computer (unless
`--force`), because the place Nickel saved is not yours; the next `pull`,
on opening or over USB, takes the server's position again, even though
the device's "last read" now looks newer.

**Dialog, "sync now", mapping on the device (built for Kobo and Tolino, not tested
on a device).** The plugin has its own dialog: what is on the pending list, which books on the device do
not sync, **Jetzt synchronisieren** (sends the pending list and always says
what came of it) and **Zuordnen …**, which offers, book by book, the library
originals that fit by title and author (from the index `device prepare`
left, so the library has to be in it). A mapping made here is saved as
`added` in `mappings.json`; the translation table comes from the original,
which never goes onto the device, so the book waits ("Zuordnung nicht
vorbereitet") until `device prepare` runs on the computer again. Open it from
a NickelMenu entry (copy `.adds/nm/nickelinksync` of the device package to
`.adds/nm/` on the e-reader; on Kobo 6.0 NickelMenu exists only as the Qt 6
fork of nicoverbruggen, on 4.x as upstream NickelMenu) or from the
**NickelInkSync** entry in the menu (⋯) of a book on the device. With Kobalt
installed neither does anything.

Each outcome shows as a short message at the bottom of the screen (in
German for now), for example "Fortschritt übernommen" with the percentage
and the device that sent it, "Fortschritt vorgemerkt" when it will be sent
later, or "Laden fehlgeschlagen" with the reason (no connection, timeout,
login refused). The texts are short because the Tolino cuts longer ones
off. `notify` in `config.ini` picks which:

| Value | Shows |
|---|---|
| `all` (default) | every outcome, also "Fortschritt ist aktuell" when there was nothing to take or send (for example when you leave a book on the page the server's position opened it on) |
| `errors` | only what went wrong or was left undone: server not reached, position not taken, position not sent |
| `none` | nothing; the log still has everything |

**With [Kobalt](https://github.com/nicoverbruggen/kobalt):** Kobalt, a
reader that runs inside Nickel, writes the reading positions itself and
is getting a KOSync client of its own. While Kobalt is installed, the
plugin switches itself off: it writes nothing into the device database and
sends nothing, says so once in a message ("NickelInkSync ist aus", about
20 seconds after the e-reader starts) and notes it in the log at every
start. The plugin stays installed and works
again once Kobalt is removed (after the next start). On the computer,
`pull --write` and "Get" in the desktop client refuse a device with Kobalt
on it; `push` and "Send" only warn. A leftover `.adds/kobalt` folder
without its file `uninstall` (Kobalt's own way to remove it) does not
count.

*Override (not supported, at your own risk):* an empty file
`.adds/NickelInkSync/ignore-kobalt` makes the plugin run even though Kobalt
is installed (the log says "Kobalt is installed, but ... exists: syncing
anyway"). Turn off Kobalt's own KOSync first. That is required, but it does
not remove the whole conflict: Kobalt also writes the reading position into
Nickel's database itself. If you are unsure, do not create the file.

**Uninstall:** create an empty file `.adds/NickelInkSync/uninstall`, eject
and power the e-reader off and on again (the file is only checked when it
starts).

**With [NickelStorygraph](https://github.com/dkuester/NickelStorygraph):**
both hook the moment a book opens. The fix that lets them chain is merged
in NickelStorygraph (its PR #16); use a current version. An older one can
bypass NickelInkSync's opening hook, and then a book opens without fetching
the server's position (the log says "opening hook: another mod …").

## Devices and books

- On the computer (USB): Kobo on firmware 4.x and 6.x, Tolino Shine 5,
  Shine Color and Vision Color on firmware 5.x. **Tested** are only the
  Kobo Clara BW 6.0.279225, the Kobo Libra 2 4.38.23852 and the Tolino
  Shine Color 5.18.279364, and on the Tolino only as far as release 0.1.0
  goes (see [Project status](#project-status)); the plugin is experimental
- Sideloaded kepub and EPUB books without DRM
- For now, put the **same file** on every device. The sync server tells
  books apart by a hash of the file, so a kepub on one device and the original
  EPUB on another count as two different books. A kepub syncs only once it
  is mapped to its original EPUB (see [Book mapping](#book-mapping-in-progress)).

## History

This repository used to hold `inksync`, a Kobo-to-Obsidian export of
highlights and reading time. It was removed when the project changed scope.
The last version is in the Git history before the scope change.

## Build

Needs a stable [Rust](https://rustup.rs) toolchain.

```sh
cargo build --release
```

The binary is `target/release/nickelinksync`. HTTPS uses `rustls` with
built-in root certificates, so no OpenSSL is needed, also not on the device.

For the device (Kobo and Tolino, 32-bit ARM), build a statically linked binary
with [cargo-zigbuild](https://github.com/rust-cross/cargo-zigbuild):

```sh
rustup target add armv7-unknown-linux-musleabihf
pip install cargo-zigbuild   # also installs Zig
just build-device
```

The binary is `target/armv7-unknown-linux-musleabihf/release/nickelinksync`.
`just check-device` also runs `--version` in an ARM container (needs Docker).

The plugin (`plugin/`, NickelHook as a submodule) is built for Qt 6.5.2 in
the toolchain image `ghcr.io/dkuester/nickelstorygraph-toolchain` (Docker,
amd64): `just plugin` gives `plugin/Kobo.tgz`, `just package` puts it
together with the device binary into `dist/NickelInkSync/`. The Qt 5 build
for Kobo 4.x comes from the same source in NickelTC (`strayrose/nickeltc`):
`just plugin-qt5` gives `plugin/KoboRoot.tgz`. Clone with
`--recurse-submodules`, or run `git submodule update --init`.
Each CI run uploads the same file as the artifact `nickelinksync-armv7-musleabihf`.

### Release

A tag `v*` starts `.github/workflows/release.yml`. It checks that the tag
is the version in `Cargo.toml` and `gui/Cargo.toml`, builds the macOS and
Windows files and the device package on their platforms, and drafts a
GitHub release with them, `SHA256SUMS` and the notes from
`.github/release-notes.md` (English, then German). Nothing is published:
the draft waits for the owner. Started by hand (Actions → Release → Run
workflow) it is a trial run that only builds the files as artifacts.

```sh
# after setting the version in Cargo.toml and gui/Cargo.toml
git tag v0.1.0 && git push origin v0.1.0
```

## Support

| | |
|---|---|
| Bugs and ideas | [Issues](https://github.com/dkuester/NickelInkSync/issues). Please include your device model and firmware version. |
| Contributing | See [Contributing](#contributing). |

## Credits

NickelInkSync builds on the work of these projects and their maintainers.

**Code it uses**

| Project | By | License | What for |
|---|---|---|---|
| [NickelHook](https://github.com/pgaskin/NickelHook) | Patrick Gaskin | MIT | Hooking Nickel; the plugin is built on it |
| [NickelHook, branch `qt6-support`](https://github.com/nicoverbruggen/NickelHook/tree/qt6-support) | Nico Verbruggen | MIT | Qt6 port of NickelHook for firmware 5.x, the plugin's submodule |
| [kepubify](https://github.com/pgaskin/kepubify) 4.0.4 | Patrick Gaskin | MIT | Shipped with the macOS app: converting EPUBs to kepubs when copying to a Kobo |
| Rust crates: [clap](https://github.com/clap-rs/clap), [md-5](https://github.com/RustCrypto/hashes), [quick-xml](https://github.com/tafia/quick-xml), [rusqlite](https://github.com/rusqlite/rusqlite) (with [SQLite](https://sqlite.org)), [serde](https://github.com/serde-rs/serde), [ureq](https://github.com/algesten/ureq) (with [rustls](https://github.com/rustls/rustls)), [zip](https://github.com/zip-rs/zip2) | their authors | MIT / Apache-2.0, SQLite public domain | The CLI (see `Cargo.toml`) |

**Ideas and documentation, no code** (re-implemented from the described
behavior; the AGPL-3.0 projects are references only, see
[SCOPE.md](SCOPE.md#license))

| Project | By | License | What for |
|---|---|---|---|
| [KOReader](https://github.com/koreader/koreader) | the KOReader developers | AGPL-3.0 | The partial MD5 book hash, XPointers, the reading-progress sync |
| [koreader-sync-server](https://github.com/koreader/koreader-sync-server) | the KOReader developers | AGPL-3.0 | The KOSync protocol |
| [BookOrbit](https://github.com/bookorbit/bookorbit) | the BookOrbit developers | AGPL-3.0 | Matching books by the KOReader hash; the planned manual book mapping |
| [Kobalt](https://github.com/nicoverbruggen/kobalt) | Nico Verbruggen | MIT | How Nickel caches books (`Cache<Volume>`) and how to write progress through Nickel itself |
| [Amazon Ion 1.0](https://amazon-ion.github.io/ion-docs/) | Amazon | specification | Reading KFX books (Kindle feasibility check) |

## License

[MIT](LICENSE)
