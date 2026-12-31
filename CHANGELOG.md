# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).


## [Unreleased]

## [0.6.3] - 2026-12-31

### Changed

- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.27.4). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038.

## [0.6.2] - 2026-11-14

### Security

- **mailparse v0.3.1, with `golang.org/x/net` v0.62.0 and `golang.org/x/text`
  v0.43.0** (from v0.52.0 and v0.35.0). Nothing this tool calls was affected:
  mailparse uses only the tokenizer of `x/net/html`, and the advisories
  `govulncheck` listed for that package are in `Parse` and `Render`. The
  update takes the affected code out of the build rather than leaving that
  argument to be made again.

### Changed

- **Building from source needs Go 1.27.4 or later** (`go.mod`; it was 1.26.1),
  the release whose standard library carries the fixes published so far.
- **`make package` runs the vulnerability check first** (`make vuln`).
  `make check` already ran it; a release could still be packaged without
  running `check`.

## [0.6.1] - 2026-11-07

### Fixed

- **mailparse v0.3.0.** An address field that does not parse as RFC 5322 is
  now read by a lexer and a small grammar: every address in it is kept (a
  missing comma no longer drops one), and none is made up from a comment, a
  quoted display name or words glued together. A crafted .msg whose compressed
  RTF nests `\field` groups no longer panics, and unclosed parentheses in an
  address field no longer take quadratic time. Well-formed mail reads as
  before (18 real messages compared, no difference).

## [0.6.0] - 2026-11-07

The move to [mailparse](https://github.com/nlink-jp/mailparse) is redone, together with
eml-to-jsonl, mail-analyzer and mail-analyzer-local, so the four read mail the same way. The
changes below are against v0.4.0, the last release before the move; the differences from v0.5.0
follow them.

### Changed

- **The `.msg` is read by mailparse v0.2.0** instead of an in-tool reader on the community packages
  `richardlehane/mscfb` and `msoleps`, which are no longer dependencies. eml-to-jsonl and msg-to-jsonl
  now print one schema from one shared mapping (`internal/parser/email.go`, identical in both).
  For the same input:
  - `date` is filled (it was empty for real Outlook files).
  - A received `.msg` is read from its internet headers, as eml-to-jsonl reads them (a `message_id`
    the MAPI properties lacked is found there); a Bcc known only to the recipient table is taken from there
    with a `bcc_from_mapi` warning, and recipients are split into To, Cc and Bcc by the table (a Bcc
    recipient was listed in `to`).
  - Mailboxes are written in RFC 5322 form: a display name with a comma or anything but atom
    characters and spaces is quoted, so it reads back as one mailbox.
  - An embedded message is listed as an attachment and parsed into `message`.
  - A body that exists only in the compressed RTF is output; an RTF copy of another body is not.
  - Japanese code pages 50220–50222 (ISO-2022-JP) and 51932 (EUC-JP) are decoded.
  - Files larger than 64 MiB are refused; anything that is not a `.msg` is an error.

### Added

- `sender`, `reply_to` (array), `return_path` (`<>` for a bounce) and `references`.
- `attachments[].message`: an attached message (`message/rfc822`, an embedded `.msg`, or a message
  recognized by its content) parsed into the same shape, without `source`, up to three levels deep.
- `warnings`: what the parser met and handled instead of failing, as `{code, detail, part}` with
  mailparse's stable codes. Always an array; a nested message carries its own.

### Compared with v0.5.0

- `warnings` is always an array (it was omitted when empty).
- `sender`, `reply_to`, `return_path`, `references` and `attachments[].message` are new.
- The size limit is mailparse's 64 MiB (it was 100 MiB).

### Fixed

- The deferred `Close` call passes `errcheck`.

## [0.5.0] - 2026-11-07

### Changed

- **`.msg` files are read with [mailparse](https://github.com/nlink-jp/mailparse) v0.2.0**, the
  organization's mail parser, instead of an in-tool reader on the community packages
  `github.com/richardlehane/mscfb` and `msoleps`, which are no longer dependencies. Output changes:
  - `date` is filled: fixed-length MAPI properties (`__properties_version1.0`) are read now, so the
    submit or delivery time is found. It was always empty for real Outlook files.
  - With internet headers (`PR_TRANSPORT_MESSAGE_HEADERS`), `from`, `to`, `cc`, `bcc`, `subject`,
    `message_id` and `date` come from those headers (as eml-to-jsonl reads them), not from MAPI
    properties. A Bcc known only to the recipient table (the sender's copy) is still output, from
    that table, with a `bcc_from_mapi` warning; a table recipient the headers do not name is reported
    as `mapi_header_mismatch`. Addresses are parsed before display names are decoded, so a comma in
    a quoted name no longer splits a mailbox.
  - A display name holding `<`, `>`, `@`, `,`, `;`, `:`, `"` or `\` is written as an RFC 5322
    quoted-string (`"Alice, Sales" <alice@example.com>`), as eml-to-jsonl writes it, so a name that
    decodes to an address cannot pass for one.
  - A message with neither recipient objects nor headers still gets `to`/`cc`/`bcc` from Outlook's
    display lists (names only), now with a `recipient_type` warning.
  - A From field with several mailboxes is written as one comma-separated `from`.
  - Code pages 50220–50222 (ISO-2022-JP), 51932 (EUC-JP) and other code pages mailparse knows are
    decoded, and `encoding` names them; `encoding` now also reports a codepage-encoded HTML body.
  - A body found only in the compressed RTF (an HTML message whose HTML exists only there) is output.
  - Embedded-message attachments are listed (`application/vnd.ms-outlook`, size 0) instead of
    dropped, and their own attachments no longer mix into the outer message's.
  - Files over 100 MiB are refused with an error; decoded data is bounded at 200 MiB per file.

### Added

- **`warnings`**: what the parse met and worked around — `no_transport_headers`, `bcc_from_mapi`,
  `mapi_header_mismatch`, `recipient_type`, a damaged compound file, a guessed charset, a limit — as
  `{code, detail, part}` with mailparse's stable codes. Omitted when there are none.

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).
- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Documentation

- The pipe examples and comparisons named lite-llm, which is archived; they name
  its successor, llm-cli, in the form its README documents for piped data
  (`… | llm-cli -s "<instruction>"`).
- The pipe examples named llm-cli, which is now archived too; they name its
  successor, lagent, in the form it documents for piped data
  (`… | lagent -p "<instruction>"`).

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.4.0] - 2026-07-12

### Added

- **`LICENSE` file (MIT).** The repository previously had no license file;
  it is now MIT-licensed and the license is bundled in every release archive.

### Removed

- **darwin/amd64 (Intel) pre-built binary.** macOS releases now ship
  **arm64 only**, per the org-wide policy (darwin is Apple-Silicon only; no
  universal binaries). Intel Mac users can build from source.

### Changed

- **Linux release archives are now `.tar.gz`** (darwin/windows remain `.zip`),
  per `nlink-jp/.github` CONVENTIONS.md §Release Archive Standard. Archives
  now bundle `README.md` + `LICENSE` alongside the canonical binary.
- **darwin code-signature identifier** is now the canonical `msg-to-jsonl`
  (was `msg-to-jsonl-darwin-arm64`), set via `codesign -i` so it stays stable
  after the archived binary is renamed to its canonical name.

No change to the binary's behaviour — a packaging / build-config release.

## [0.3.1] - 2026-05-23

### Added

- **`package` Makefile target.** Builds all 5 platforms, signs darwin
  binaries with Developer ID, zips each with README.md using
  versioned naming (`msg-to-jsonl-vX.Y.Z-<os>-<arch>.zip`), and
  notarizes the darwin zips.

### Changed

- **Darwin releases are now Developer ID signed and Apple-notarized.**
  `msg-to-jsonl-v0.3.1-darwin-{amd64,arm64}.zip` carry full Apple
  Developer ID Application signatures and notarization tickets from
  Apple. End users on macOS no longer need to bypass Gatekeeper
  with right-click → Open or `xattr -d com.apple.quarantine` on
  first launch; local users who place `msg-to-jsonl` under
  Dropbox-synced (or any other FileProvider-managed) paths are no
  longer killed by macOS's ad-hoc + provenance distrust policy.
  Pipeline: `scripts/codesign-darwin.sh` +
  `scripts/notarize-darwin.sh`, driven by `make package`. Adopts
  the org-wide convention in `nlink-jp/.github` CONVENTIONS.md
  §Code Signing.
- **Release zip filenames now embed the version**
  (`msg-to-jsonl-vX.Y.Z-<os>-<arch>.zip`), aligning with sibling
  util-series tools. v0.3.0 assets used version-less names.

No behaviour change to the binary itself — feature-wise this is
identical to v0.3.0.

## [0.3.0] - 2026-03-30

### Added

- **`received` field** — All Received headers extracted from MAPI transport headers (property 0x007D) and included as a string array. Handles RFC 2822 folded headers.

## [0.2.0] - 2026-03-28

### Changed

- **Breaking:** renamed from `lite-msg` to `msg-to-jsonl`.
  - Repository: `github.com/nlink-jp/msg-to-jsonl`
  - Module path: `github.com/nlink-jp/msg-to-jsonl`
  - Binary name: `msg-to-jsonl`
  - Moved from lite-series to util-series.

## [0.1.1] - 2026-03-27

### Security

- Added per-stream memory cap (`maxStreamSize = 50 MiB`) using `io.LimitReader`
  when reading MAPI streams from OLE2 compound files, preventing memory exhaustion
  from maliciously oversized streams in crafted MSG files.


## [0.1.0] - 2026-03-27

### Added

- Initial release.
- `msg-to-jsonl`: reads Outlook MSG files from stdin, file arguments, or directories and outputs structured JSONL.
- Extracts headers: From, To, Cc, Bcc, Subject, Date, Message-Id, In-Reply-To, X-Mailer.
- Outputs the same JSON schema as eml-to-jsonl for pipeline compatibility.
- Handles Unicode (UTF-16LE) and String8 (codepage-encoded) MAPI properties.
- Supports Japanese charsets: Shift_JIS (CPID 932), EUC-KR, GBK, Big5, and common Windows codepages.
- Decodes HTML body with UTF-16LE BOM and codepage detection.
- Structured recipient parsing (To/CC/BCC) from MAPI recipient storages.
- Attachment metadata (filename, MIME type, size) without embedding binary content.
- X.400/Exchange internal addresses silently ignored; SMTP addresses preferred.
- `--pretty` flag for human-readable JSON output.


[0.1.1]: https://github.com/nlink-jp/msg-to-jsonl/releases/tag/v0.1.1
[0.1.0]: https://github.com/nlink-jp/msg-to-jsonl/releases/tag/v0.1.0
