# Claude-Eml-Toolkit

Claude Code plugin **`email-toolkit`**: the one email plugin. It covers two jobs:

1. **Working with `.eml` exports**: turn them into artefacts you can actually use,
   such as a threaded PDF of a correspondence chain, extracted attachments,
   Markdown for another agent, a redacted copy for a third party, or a numbered
   evidence bundle for a complaint. Built because nothing else reconstructs a
   **thread** and nothing else handles **right-to-left** text. See
   [`docs/prior-art.md`](docs/prior-art.md).
2. **Batching outbound mail** (formerly the EmailBatcher plugin): mail to chosen
   recipients is held and released as one consolidated digest on a schedule or
   threshold, with an `[URGENT]` override. See [Outbound batching](#outbound-batching).

```bash
claude plugins install email-toolkit@danielrosehill
```

## Skills: .eml processing

| Skill | Does |
| --- | --- |
| `parse-thread` | `.eml` / directory / `.mbox` → normalised thread JSON. Run first; everything else consumes it. |
| `thread-to-pdf` | The chain as one paginated PDF, with per-block bidi resolution. |
| `extract-attachments` | Attachments to disk, deduplicated by SHA-256, with a manifest. |
| `thread-to-markdown` | Structured Markdown for agents and repos. |
| `redact-thread` | Mask addresses, IDs, accounts, cards, IBANs, then render. |
| `bundle-evidence` | Exhibit bundle with per-source hashes. |


## Outbound batching

For the client who wants one update a day instead of ten, or a team (and its
agents) feeding one queue. Several people queue updates; a server sends each
recipient one digest at the agreed time from an agreed address.

- The **deployment** is a private git repo of markdown and JSON files: team
  profiles, recipients and their cadence, and the queue.
- A **server** runs `tick` every 5 minutes (systemd timer or cron; templates in
  `skills/batch-setup-server/templates/`).
- One stdlib Python CLI does the work: [`scripts/emailbatcher.py`](scripts/emailbatcher.py),
  JSON out, no dependencies. `init` copies it into each deployment's `bin/`.
- Design and test notes: [`docs/batching-design.md`](docs/batching-design.md).
- Workstation config: `${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/email-batcher/config.json`
  (directory name kept as `email-batcher` so existing setups keep working).

| Skill | Does |
| --- | --- |
| `batch-setup` | Create a batching deployment, or join one as a team member. |
| `batch-setup-server` | Install the release runner (systemd timer or cron) on a server. |
| `batch-manage-team` | Add or update team member profiles. |
| `batch-manage-recipients` | Recipient addresses, cadence, send time, thresholds, urgent policy. |
| `batch-queue-update` | Queue an update for the next digest, or send it urgently. |
| `batch-status` | What is pending per recipient and when it goes out. |
| `release-batch` | Preview, send now, or withdraw an item. |
| `batch-workspace-intake-rule` | v0.2: the Google Workspace rule that diverts mail for batched recipients to a staging address. |

**v0.2 (in progress)** replaces the git queue with interception: you write to
the recipient's real address, a Workspace content-compliance rule diverts it to a
staging address, and a Cloudflare Email Worker stores it in D1 for release. Intake
was confirmed by live test on 2026-11-29; release, digest and sending are not
built yet. The Worker is server code and lives in
[danielrosehill/EmailBatcher](https://github.com/danielrosehill/EmailBatcher)
(`worker/`, deployed by `.github/workflows/deploy-worker.yml`), not in this plugin.

## Right-to-left

Hebrew and Arabic threads render correctly, and mixed threads render correctly
per paragraph — an English reply quoting Hebrew keeps both directions right.

There is deliberately **no separate RTL mode**. Real correspondence is mixed, so
a per-document switch gets the interesting cases wrong. Direction is resolved
per block from the text itself.

The mechanism, and the WeasyPrint limitation that forces it, are in
[`docs/bidi-constraint.md`](docs/bidi-constraint.md). Read that before changing
direction behaviour — in particular, **`pdftotext` is not a valid way to check
it** and will show a correct render as broken.

## Setup (.eml processing)

```bash
cd "$(dirname "$0")"
uv venv .venv
source .venv/bin/activate
uv pip install weasyprint beautifulsoup4
```

Hebrew needs a Hebrew-capable font installed; the stylesheet asks for
`IBM Plex Sans Hebrew` then `DejaVu Sans`. Missing fonts render as boxes rather
than erroring.

## CLI (.eml processing)

The skills wrap this; it is also usable directly.

```bash
PYTHONPATH=scripts python3 -m eml_toolkit.cli parse       <src> --out thread.json
PYTHONPATH=scripts python3 -m eml_toolkit.cli pdf         <src> --out chain.pdf [--redact] [--keep a,b]
PYTHONPATH=scripts python3 -m eml_toolkit.cli html        <src> --out chain.html
PYTHONPATH=scripts python3 -m eml_toolkit.cli markdown    <src> --out thread.md
PYTHONPATH=scripts python3 -m eml_toolkit.cli attachments <src> --out ./attachments
```

Every subcommand emits JSON on stdout so a skill can consume the result without
parsing prose.

## Status

.eml processing: threading, rendering, bidi, redaction and attachment extraction are
implemented and tested against the fixtures in `tests/`. `bundle-evidence` is
currently a documented procedure over the other commands rather than a single
subcommand.

## History

- **2026-12-06**: plugin renamed `eml-toolkit` → `email-toolkit` (v0.2.0) and
  made the single email plugin. Folded in the Claude plugin parts of
  [EmailBatcher](https://github.com/danielrosehill/EmailBatcher) at
  `8cc9ece0f41f3823d50ba57f0cdbc63e9b6106c8` (plugin `email-batcher` v0.1.1):
  its eight skills (renamed with a `batch-` prefix except `batch-status` and
  `release-batch`), `scripts/emailbatcher.py`, the systemd/cron templates and
  `docs/design.md` (now `docs/batching-design.md`). Its README, CLAUDE.md and
  plugin.json are kept in [`earlier/EmailBatcher/`](earlier/EmailBatcher/). The
  Cloudflare Worker and its deploy workflow stayed in the EmailBatcher repo.
  The GitHub repo keeps its name `Claude-Eml-Toolkit`; the Python package is
  still `eml_toolkit`.
