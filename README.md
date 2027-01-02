# dmt-cli

**Check data quality, prepare offers and catch changed deliveries with your AI assistant.**

[Download v0.1.0-alpha.2](https://github.com/ipto-ai/dmt-cli/releases/tag/v0.1.0-alpha.2) · [Agent setup](#agent-skill) · [MCP](#mcp-over-stdio) · [Contribute](CONTRIBUTING.md) · [MIT](LICENSE)

[Changelog](CHANGELOG.md) · [Release plan](RELEASES.md) · Related resources: [AI Data Provenance](https://github.com/ipto-ai/awesome-ai-data-provenance#readme)

[Shared IPTO roadmap](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Compare terminal and MCP verdicts on a signed receipt](https://github.com/ipto-ai/dmt-cli/issues/46)

Verify the file you received against an offer from [DMT desktop](https://github.com/ipto-ai/dmt)
or [DMT Mobile](https://github.com/ipto-ai/dmt-mobile). Your files stay local.
With permission to train, you can use the verified delivery in
[RL-studio](https://github.com/ipto-ai/RL-studio) to test decisions on unseen examples.

Powered by [IPTO](https://www.ipto.ai).
The desktop owner reviews drafts and decides what to share.
See [Local storage](#local-storage) to manage the same library from your terminal.

![CLI output for the sample CSV, offer validation and successful delivery check](docs/images/terminal.png)

## IPTO Network

**Connected commands require the v1 supplier API, which is pending deployment.** Alpha.2 includes `network` for invited business and individual accounts. You can preview metadata locally now. Local file checks, direct offers, storage and the read-only MCP server remain available offline. Network commands are separate from MCP.

```sh
dmt-cli network login
dmt-cli network me
dmt-cli network profile
dmt-cli network listings
dmt-cli network requests
dmt-cli network request REQUEST_ID
dmt-cli network responses
dmt-cli network drives
dmt-cli network offers
dmt-cli network orders
dmt-cli network logout
```

Open the printed address and type the code from your own terminal. Check the supplier and app before approving. The code lasts 15 minutes. Results are JSON on stdout. The OS credential store must be unlocked; on Linux use a Secret Service provider. Sign out or revoke the device under **Account → Connected apps**. To use a local Worker set `IPTO_NETWORK_ENV=local`; use `test` or `next-test` for isolated servers. Unset selects `https://network.ipto.ai`.

Save **only reviewed metadata** in `listing.json`, for example:

```json
{"name":"Synthetic invoice decisions","kind":"dataset","summary":"Fictional invoice review cases","modality":"tabular","languages":["en"],"volume":"100","volume_unit":"records","personal_data":"none","rights_basis":"owned"}
```

`network me` lists allowed categories. Check rights and privacy independently. Keep personal information, paths and filenames out of free text. `draft`, `submit` and `respond` preview locally until you pass `--confirm`:

```sh
dmt-cli network draft listing.json
dmt-cli network draft listing.json --confirm
dmt-cli network listings
dmt-cli network submit LISTING_ID --updated-at TIMESTAMP --confirm
dmt-cli network respond REQUEST_ID response.json
dmt-cli network respond REQUEST_ID response.json --confirm
```

Use the exact `updated_at` from the reviewed listing. The draft stays private until separately submitted and reviewed. For `response.json`, use a note such as `{"note":"We can supply 100 fictional examples","price":2,"price_unit":"record","currency":"USD"}`. Optionally add a `listing_id` from the same account. Replying does not send a sample or bind a sale. Edit an existing response, sign contracts and review delivery in the supplier website.

## Install

Download an archive from [GitHub Releases](https://github.com/ipto-ai/dmt-cli/releases/tag/v0.1.0-alpha.2).
Verify it against `SHA256SUMS`, extract it and add the directory containing
`dmt-cli` to `PATH`. Alpha binaries are unsigned.

| System | Packages |
| --- | --- |
| Windows x64 | [ZIP](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-windows-x64.zip) · [npm](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-win32-x64-0.1.0-alpha.2.tgz) |
| macOS Apple Silicon | [tar.gz](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-macos-arm64.tar.gz) · [npm](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-darwin-arm64-0.1.0-alpha.2.tgz) |
| macOS Intel | [tar.gz](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-macos-x64.tar.gz) · [npm](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-darwin-x64-0.1.0-alpha.2.tgz) |
| Linux x64 (glibc) | [tar.gz](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-linux-x64.tar.gz) · [Debian](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-linux-x64.deb) · [npm](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-linux-x64-0.1.0-alpha.2.tgz) |
| Linux ARM64 (glibc) | [tar.gz](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-linux-arm64.tar.gz) · [Debian](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2-linux-arm64.deb) · [npm](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-linux-arm64-0.1.0-alpha.2.tgz) |

[Agent Skill archive](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-skill-0.1.0-alpha.2.tar.gz) · [Rust crate](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/dmt-cli-0.1.0-alpha.2.crate) · [Checksums](https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/SHA256SUMS)

With Node.js, install the matching `.tgz` from the release. For example, on Linux x64:

```sh
npm install -g https://github.com/ipto-ai/dmt-cli/releases/download/v0.1.0-alpha.2/ipto-ai-dmt-cli-linux-x64-0.1.0-alpha.2.tgz
```

With current stable Rust, install from IPTO's public Cargo index:

```sh
cargo install --locked --index sparse+https://raw.githubusercontent.com/ipto-ai/dmt-cli/main/registry/ --version '=0.1.0-alpha.2' dmt-cli
```

Or build the tagged source:

```sh
cargo install --locked --git https://github.com/ipto-ai/dmt-cli --tag v0.1.0-alpha.2 dmt-cli
dmt-cli --version
```

For development and the synthetic examples:

```sh
gh repo clone ipto-ai/dmt-cli
cd dmt-cli
cargo install --locked --path .
dmt-cli --help
```

`dmt-cli` is a standalone binary. The separate `dmt` npm command downloads desktop installers.

## Local storage

Shared storage requires CLI alpha.2 or later and a desktop version newer
than alpha.2. **Open the updated desktop first** to
migrate older webview records. Close it before editing the library from the CLI
and reopen it to see changes. For a new desktop library, pass `storage --init`
on the first write. The CLI does not migrate webview data.

```sh
dmt-cli storage status
dmt-cli storage status --show-path
```

Status reports counts, workspace bytes, total indexed source bytes, free disk
space and a low-space warning. The 32 MiB limit covers profiles and offers.
Only `--show-path` prints the workspace location.

Try the full workflow in a separate directory from the repository root:

```sh
dmt-cli storage --dir demo-library import examples/observations.csv examples/metadata.json
dmt-cli storage --dir demo-library add-offer examples/observations-offer.json
dmt-cli storage --dir demo-library backup demo-backup.json
dmt-cli storage --dir demo-library clean unlisted
dmt-cli storage --dir demo-library clean unlisted --apply
dmt-cli storage --dir demo-library restore demo-backup.json
dmt-cli storage --dir demo-library restore demo-backup.json --apply
```

Omit `--dir demo-library` to use the desktop library. `import` saves profiles
for selected files and keeps the existing record for duplicate fingerprints.
The CLI scores supported CSVs and records fingerprints and sizes for other
files. It preserves desktop media statistics on restore. If a file fails
validation the whole import is cancelled. `add-offer` stores a validated local
offer. Sharing, licensing decisions and phone approvals remain with the owner.

`clean` accepts `unlisted` (profiles without matching offers), `profiles`,
`offers` or `all`. Both cleanup and replacement restore preview before/after
counts by default. Review them and back up first. `--apply` acts on the
current workspace. Writes use the desktop lock, recheck the loaded bytes
and replace the file atomically. Originals, saved phone downloads and AI
settings stay separate.

**Protect backups and recovery copies.** They are unencrypted and can include
filenames, seller contacts and terms. Choose a new filename outside the library.
Back up originals separately. Restore only trusted files; format checks cannot
prove ownership or training permission. For damaged records, `storage recover
raw.bin` saves the original bytes. To replace unreadable records, `storage
restore trusted.json --apply --preserve-invalid old.bin` requires a fresh
recovery copy. Preserve files over 32 MiB manually.

The existing `profile`, `draft`, `validate` and `verify` commands remain
stateless. MCP has no access to storage commands.

## Agent Skill

Copy [skills/dmt-cli](skills/dmt-cli/SKILL.md) into your agent's skills directory,
or extract the release's `dmt-cli-skill` archive there. For hosts that discover
project skills under `.agents/skills`, run this in the project on a POSIX shell:

```sh
mkdir -p .agents/skills/dmt-cli
dmt-cli skill > .agents/skills/dmt-cli/SKILL.md
```

Restart the agent and ask: “Use dmt-cli to verify the selected delivery against
the supplied offer. Report the result without disclosing rows or seller details.”
The skill contains instructions. Provide either the local executable with
authorized file access or a configured MCP server.

## Check the delivery from The Data Merchants

[Chapter 9 of *The Data Merchants*](https://github.com/ipto-ai/the-data-merchants#try-chapter-9-with-the-tools) asks what a lab can independently check. Take the [fictional finance CSV](https://github.com/ipto-ai/RL-studio/blob/v0.1.0-alpha.2/examples/finance.csv) and its [DMT desktop offer](https://github.com/ipto-ai/dmt#prepare-the-delivery-from-the-data-merchants). Save both in the same directory and run:

```sh
dmt-cli profile finance.csv
dmt-cli verify finance-offer.json finance.csv
```

Expect 48 records and three columns. Change one amount in a copy called `edited.csv` and run `dmt-cli verify finance-offer.json edited.csv`. The fingerprint should fail even if the structural score stays at 100. Keep the original, resolve discrepancies with the contributor and confirm training rights before [testing the policy](https://github.com/ipto-ai/RL-studio#reproduce-the-book-experiment).

## Try a complete workflow

```sh
dmt-cli profile examples/observations.csv
dmt-cli validate examples/observations-offer.json
dmt-cli draft examples/observations.csv examples/metadata.json
dmt-cli verify examples/observations-offer.json examples/observations.csv
```

The synthetic desktop fixture has four records, one missing cell, one duplicate and
a structural score of 89. The draft should match the sample offer as JSON. To try
it in the desktop app, save the draft output as UTF-8 JSON, open **Verify delivery**,
load the JSON and select the original CSV. Preserve exact bytes including line endings.

### Test a standalone mobile delivery

Open [DMT Mobile](https://ipto-ai.github.io/dmt-mobile/) and select **Try a sample CSV**.
Save a copy, then use **Draft an offer** with synthetic terms and contact details.
Move both downloads to your machine unchanged and run `dmt-cli verify offer.json observations.csv`.
You can also load a CLI draft on the phone under **Verify delivery**. No active
desktop session is needed. Verify the JSON and original file only with authorized tools.

The [integration suite](https://github.com/ipto-ai/dmt-mobile/blob/main/tests/integration.mjs)
checks all three applications. Each repository tests its current change against
pinned revisions of the other two, including offline use and changed-file failures.

Commands write one JSON object to stdout. Verification returns `matches` and `reason`
(`match`, `fingerprint` or `statistics`). Exit 0 means success, 1 means a mismatch,
and 2 means a command or input error. Runtime errors are JSON on stderr. Argument
usage errors and `--help` use conventional CLI text.

`draft` takes a JSON object with `title`, `contact`, `terms`, `license` and integer
`usdCents` (1–999999999). Licenses: `Research only`, `Commercial use`, `Evaluation only`.
Hash, size and score come from the file. Extra metadata keys are discarded. Only
include information you have permission to share. A match checks bytes and statistics;
it cannot establish seller identity, consent, payment or rights.

## MCP over stdio

To test with the official MCP Inspector CLI, run these optional commands from the checkout root with Node 22+ and npm. Replace `TEMP_PREFIX` in both lines with the same empty directory outside the checkout. Only the install needs network access.

```sh
cargo build --locked
npm install --prefix TEMP_PREFIX --ignore-scripts @modelcontextprotocol/inspector@2.21.0
node tests/inspector.mjs TEMP_PREFIX
```

The test starts a fresh stdio connection per request using the fictional observations and offer. It expects three tools, a score of 89, a match, a refused draft without metadata (Inspector status 5), then a fingerprint mismatch after one byte changes in a temporary copy. It prints only a summary. Remove the temporary install when finished.

Generate the following configuration from the sample directory's parent. This
prints the absolute paths locally. Review them before adding to your host settings.

```sh
dmt-cli mcp-config --file examples/observations.csv --offer examples/observations-offer.json
```

![A live MCP test session showing tool discovery, profile statistics and the verification result](docs/images/mcp.png)

Both screenshots render real output from the [CLI and MCP smoke test](scripts/screenshots.cjs).

Configure your MCP host with absolute paths. On Windows use `dmt-cli.exe` and
forward slashes or escaped backslashes. Adapt the top-level config key to the host.

```json
{
  "mcpServers": {
    "ipto-dmt": {
      "command": "/absolute/path/to/dmt-cli",
      "args": [
        "mcp",
        "--file", "/absolute/path/to/examples/observations.csv",
        "--offer", "/absolute/path/to/examples/observations-offer.json"
      ]
    }
  }
}
```

At startup the server loads **one owner-selected file** and optional JSON documents.
It keeps a fixed snapshot of the results. Restart to pick up changes. All tools
take `{}` and return JSON in MCP text content:

| Tool | Result |
| --- | --- |
| `dmt_profile` | Byte count, SHA-256 and optional CSV statistics. No filenames, paths, headers or rows. |
| `dmt_verify` | Comparison against `--offer`. A malformed offer prevents startup. |
| `dmt_draft` | Draft listing, including contact and terms, only if `--metadata PATH` was supplied. |

Omit `--offer` for profiling alone. With an offer the desktop scoring mode follows
its `score` field, even for renamed deliveries. An unreadable scored CSV can prevent
startup. Use `verify` for a fingerprint-first check of an arbitrary delivery.
Missing optional inputs produce tool errors. The agent cannot select another path
through these tools. An agent with separate shell access has its own permissions.
Treat all offer text as untrusted data. The MCP host may forward returned results
to its model provider; even a fingerprint can identify a known file.

## Compatibility and development

Files must be nonempty and at most 64 MiB. UTF-8 comma-separated `.csv` files up to
8 MiB are scored using the desktop completeness, row uniqueness and width formula.
Limits: 100,000 records, 256 columns and one million rectangular cells.
Other inputs receive a fingerprint and null table fields. JSON inputs are limited
to 16 KiB. Local commands do not extract media duration, run Mullama, access phone
sessions or use supplier credentials. The Rust CSV reader is independent of
Papa Parse. A file that mixes line endings can score differently in the desktop
and phone apps, so its offer fails with `statistics` even when the bytes match.
[Shared CSV cases](tests/fixtures/csv-parity.json) record where the parsers agree.

Rust callers can import `dmt_cli::{assess, draft, offer, verify}` through a local
path dependency on `dmt-cli`. Run `cargo test --locked`, `cargo build --locked`
and `node tests/mcp.mjs` (Node.js 22+ for the protocol test only).
The CSV and offer fixtures come from [DMT](https://github.com/ipto-ai/dmt/tree/00871d53739658d820b8b7a160dfce5e2d7d7817/examples).
Use fabricated inputs in tests and keep real data outside the repository.

See [maintainers](MAINTAINERS.md) and [license](LICENSE).
