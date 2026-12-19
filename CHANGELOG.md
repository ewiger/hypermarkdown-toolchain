# Changelog

Toolchain versions are independent of HyperMarkDown's. A published release is
immutable.

## [Unreleased]

## [0.8.0] — 2026-12-19

### Added

- **`len` 0.3.0**, the program of the LEN language (`ewiger/len` `v0.3.0`), in
  all five archives as `bin/len`, or `bin/len.exe` on Windows, with its
  licence at `licenses/len/LICENSE`. It checks LEN modules and evaluates the
  `len#eval` cells of cards. `d2` 0.9.0, `hql` 0.8.0, `hmd-lsp` 0.1.0 and
  `merman-cli` 0.11.0 are unchanged.
- The release check starts `len` on each platform. It checks a module that
  declares a relation with a form of its own and states one fact in that
  form, and reads the fact back from the JSON envelope.

### Changed

- An archive is about 1.5 MiB larger than a 0.7.0 archive.
- The Linux builds of `len` need glibc 2.39 or later, which Ubuntu 24.04 has.
  Debian 12 and Ubuntu 22.04 do not, so `len` does not start there, and the
  other four programs are not affected.

## [0.7.0] — 2026-11-25

### Added

- **`merman-cli` 0.11.0**, a native Mermaid renderer that needs no browser
  (`latias94/merman` `v0.11.0`), in all five archives as `bin/merman-cli`, or
  `bin/merman-cli.exe` on Windows. HyperMarkDown draws a `mermaid#show` diagram
  cell with it, the way it draws a `d2#show` cell with `d2`. It is offered
  under MIT or Apache-2.0: the MIT text is at `licenses/merman-cli/LICENSE`,
  and the notices of the libraries it links are at
  `licenses/merman-cli/THIRD_PARTY_NOTICES.md`. `d2` 0.9.0, `hql` 0.8.0 and
  `hmd-lsp` 0.1.0 are unchanged.
- The build reads an upstream asset published as `.tar.xz`, which is how
  `merman-cli` publishes its Linux and macOS programs. It runs the system's
  `xz` for that, after the asset's digest is checked.
- A pin may name its licence file with `licenseFile`, for a tool whose archive
  has one file for each licence it is offered under, and a `notices` file that
  travels with the binary.
- The release check starts `merman-cli` on each platform with the arguments
  HyperMarkDown uses. It draws a flowchart, checks that the labels are SVG
  text and that no `foreignObject` or `script` element is written, and draws
  it again to the same bytes.

### Changed

- An archive is between 43 MiB and 55 MiB, where a 0.6.0 archive was between
  17 MiB and 28 MiB. `merman-cli` is the difference.
- The Linux builds of `merman-cli` need glibc 2.35 or later.

## [0.6.0] — 2026-11-25

### Added

- **`hmd-lsp` 0.1.0**, the HyperMarkDown language server
  (`ewiger/hypermarkdown` `lsp-v0.1.0`), in all five archives as `bin/hmd-lsp`,
  or `bin/hmd-lsp.exe` on Windows, with its licence at
  `licenses/hmd-lsp/LICENSE`. It is one native program that speaks the Language
  Server Protocol over standard input and output. `d2` 0.9.0 and `hql` 0.8.0
  are unchanged.
- The build reads an upstream asset published as a zip, which is how `hmd-lsp`
  publishes its Windows program. `d2` and `hql` publish a tarball for every
  platform.
- The release check starts `hmd-lsp` on each platform and runs one session: it
  opens a card in a vault, asks for its semantic tokens, and stops the server.

## [0.5.3] — 2026-11-25

### Changed

- **`hql` 0.8.0** (`ewiger/hql` `v0.8.0`), where 0.5.2 carried 0.7.2, on the
  same four platforms; Linux ARM64 still carries `d2` only. 0.8.0 reads a
  vault's namespace root from `location_path` in `.hmd/config.toml`, which
  defaults to the vault itself, as HyperMarkDown 0.1 specifies. 0.7.2 looked
  for `doc/wiki` and asked for the retired `wiki` key, so a cell failed in a
  vault that is only an empty `.hmd/`, which is the vault the editor's
  Initialize Vault creates. The cell protocol is unchanged.
- The release check runs its cell in a vault that is only an empty `.hmd/`.

## [0.5.2] — 2026-11-22

### Added

- **`hql` on Windows.** `hql` 0.7.2 (`ewiger/hql` `v0.7.2`), where 0.5.1
  carried 0.7.1, publishes `x86_64-pc-windows-msvc`, so the windows-x86_64
  archive carries `bin/hql.exe` beside `bin/d2.exe`. The Linux x86_64 and both
  macOS archives carry 0.7.2 as before; Linux ARM64 still carries `d2` only.
  A path an HQL program reads is written with `/` on every host, a card's
  path among them. The cell protocol is unchanged.

## [0.5.1] — 2026-11-16

### Changed

- **`hql` 0.7.1** (`ewiger/hql` `v0.7.1`), where 0.5.0 carried 0.7.0, in the
  same three archives. `import m` binds the module's name only, so a cell that
  called a non-prelude module's function bare after `import m` now writes
  `m.f(…)` or `from m import f`. The cell protocol is unchanged.

## [0.5.0] — 2026-11-15

### Changed

- **`hql` 0.7.0** (`ewiger/hql` `v0.7.0`), where 0.4.0 carried 0.6.0, in the
  same three archives. The cell protocol the VS Code extension drives is
  `--vault <dir> render --envelope json` as before, but `--vault` now names
  the vault root, the directory holding `.hmd/`: HQL reads the cards from the
  namespace root its `wiki` setting names, and refuses a directory inside a
  vault that holds no `.hmd/`. A vault that keeps its cards at its root states
  `wiki = "."`. References resolve through HyperMarkdown's own resolver, a
  project is configured by `.hql/config.toml` in place of `hql.toml`, and
  `--project` replaces `--workspace`.

## [0.4.0] — 2026-11-13

### Changed

- **`hql` 0.6.0** (`ewiger/hql` `v0.6.0`), where 0.3.0 carried 0.5.2, in the
  same three archives. The cell protocol the VS Code extension drives,
  `--vault <dir> render --envelope json`, is unchanged. The breaking changes
  are in the language: `Unit` is `Step`, a String's `length` is `size`,
  `net.socket` is `net.tcp`, and a configured id is declared under
  `[endpoint.<id>]` in `hql.toml`. `hql run`, `check`, `plan` and `boundary`
  find the vault from the program file's directory.
- Verification reads the first line of `hql --version`, since hql 0.6 adds a
  second naming its time-zone database.

## [0.3.0] — 2026-10-26

### Changed

- **`hql` 0.5.2** (`ewiger/hql` `v0.5.2`), where 0.2.0 carried 0.4.2, in the
  same three archives. Not a drop-in replacement: `--envelope json` carries a
  run's diagnostics under `diagnostics`, where it carried `reports`, and
  `--vault` refuses a directory holding neither `.hmd/` nor `hql.toml`.
- Verification runs the cell inside a vault with `.hmd/`, as the VS Code
  extension does, because hql 0.5 no longer accepts a bare directory.

## [0.2.0] — 2026-10-19

### Added

- **`hql` 0.4.2** (`ewiger/hql` `v0.4.2`), at `bin/hql` with its MIT licence at
  `licenses/hql/LICENSE`, in the linux-x86_64, macos-x86_64 and macos-arm64
  archives — the targets HQL publishes. The linux-arm64 and windows-x86_64
  archives carry `d2` only. `manifest.json` lists the tools an archive holds,
  each with its licence. Its digests are checked against the `.sha256` file HQL
  publishes beside each asset, as d2's are against its `SHA256SUMS`.
- Verification runs every binary on its own platform: `hql` runs a cell through
  `hql render --emit after --envelope json -`, the invocation the VS Code
  extension uses.

## [0.1.1] — 2026-09-14

### Fixed

- **The archives are now byte-identical across build hosts, not only across
  builds on one host.** Byte 9 of a gzip header names the OS zlib was built
  for — `0x03` on Linux, `0x13` on Darwin — so building 0.1.0 on macOS produced
  five different digests than the Linux build CI published, while both passed
  the rebuild-and-compare check because each compared against itself. The byte
  is now pinned to `0xff`, "unknown", which makes the output a function of
  `toolchain.json` alone. Nothing reads the byte; the claim in the README is
  what was wrong, and it is now true.

  The published 0.1.0 archives are unaffected and stay valid — a release is
  immutable, and their contents were never in question: the inner tar was
  already identical, and consumers pin the published digests.

## [0.1.0] — 2026-09-14

First release.

- Pins d2 to 0.9.0 (`d2lang/d2` `v0.9.0`), replacing the unpinned
  `terrastruct/d2:latest` acquisition HyperMarkDown used in CI, in the docs
  build and in the VS Code extension.
- Publishes reproducible archives for linux-x86_64, linux-arm64, macos-x86_64,
  macos-arm64 and windows-x86_64, each with `bin/d2`, upstream's MPL-2.0 licence
  text, and a `manifest.json` recording the toolchain version, the d2 version and
  the upstream digest it was built from.
