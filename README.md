# agent-memory

Lightweight memory tooling for AI agents. Scratch logs during sessions, nightly Bedrock refactor into structured domain files.

---

## How It Works

```
memory-scratch "note"          # fast append during a session
         ↓
daily/YYYY-MM-DD.log           # raw scratch log
         ↓
memory-refactor (nightly)      # Bedrock reads log → extracts records
         ↓
domains/*.md                   # structured, searchable memory files
```

`scratch-log` lets you browse and query the raw logs.

---

## Prerequisites

- Python 3.8+ (for `memory-refactor` and `scratch-log`)
- `boto3`: `pip install boto3`
- AWS account with Bedrock access (Nova Micro enabled; cheap — ~$0.001/run)

The bash scripts (`memory-scratch`, `memory-write`) have no dependencies beyond standard Unix tools.

---

## Setup

```bash
git clone https://github.com/jlines/agent-memory.git
cd agent-memory

# Install to ~/bin (or anywhere on your PATH)
cp memory-scratch memory-write memory-refactor scratch-log ~/bin/
chmod +x ~/bin/memory-scratch ~/bin/memory-write ~/bin/memory-refactor ~/bin/scratch-log

# Create memory directory
mkdir -p ~/.agent-memory/daily ~/.agent-memory/domains

# Set up your domains
cp DOMAINS.md.example ~/.agent-memory/domains/DOMAINS.md
# Edit DOMAINS.md to match your domains, then create the domain files:
touch ~/.agent-memory/domains/lessons.md
touch ~/.agent-memory/domains/projects.md
# ... etc
```

---

## Scripts

### memory-scratch

Fast append to today's scratch log. Use this during sessions to capture anything worth remembering.

```bash
memory-scratch "decided to use postgres instead of sqlite"
echo "note from stdin" | memory-scratch
memory-scratch --agent mybot "note with custom agent tag"
```

Appends `[agent HH:MM] note` to `~/.agent-memory/daily/YYYY-MM-DD.log`.

**Env vars:**
- `MEMORY_DIR` — base directory (default: `~/.agent-memory`)
- `MEMORY_AGENT` — agent name tag (default: `agent`)

---

### memory-write

Write a structured record directly to a domain file. Use when something is high-priority and can't wait for the nightly refactor.

```bash
memory-write --domain projects --type plan --title "Migrate to Postgres" --tags "db,migration" --message "Decided on Postgres. Start with schema migration script."
```

- Validates domain exists in `DOMAINS.md`
- Appends a typed, tagged, dated block to `domains/{domain}.md`
- Types: `fact` | `decision` | `lesson` | `plan` | `note`

**Env vars:**
- `MEMORY_DIR` — domains directory (default: `~/.agent-memory/domains`)
- `MEMORY_AGENT` — agent name tag (default: `agent`)

---

### memory-refactor

Nightly job: reads today's scratch log, sends it to AWS Bedrock, extracts structured records, writes them to domain files via `memory-write`.

```bash
python3 memory-refactor
python3 memory-refactor --dry-run         # preview without writing
python3 memory-refactor --date 2026-03-12 # reprocess a past day
```

Options:
- `--model` — Bedrock model ID (default: `amazon.nova-micro-v1:0`)
- `--profile` — AWS profile (default: `default`)
- `--region` — AWS region (default: `us-east-1`)
- `--workspace` — memory root (default: `~/.agent-memory`)

After a successful run, the scratch log is archived to `daily/archive/`.

**Cron example** (runs at 1 AM daily):
```
0 1 * * * /usr/bin/python3 ~/bin/memory-refactor >> ~/.agent-memory/daily/refactor.log 2>&1
```

---

### scratch-log

CLI for browsing and querying raw scratch logs.

```bash
# Run from your memory workspace root, or set MEMORY_DIR
cd ~/.agent-memory && scratch-log list
scratch-log list --limit 50
scratch-log list --date-start 2026-03-01 --date-end 2026-03-13
scratch-log list --agent mybot
scratch-log list --tag "postgres"
scratch-log summary        # today's stats
scratch-log counts         # domain keyword frequency
```

---

## Directory Structure

```
~/.agent-memory/
  daily/
    2026-03-13.log        ← today's scratch log
    archive/
      2026-03-12.log      ← archived after refactor
    refactor.log          ← refactor run history
  domains/
    DOMAINS.md            ← domain registry (required)
    lessons.md
    projects.md
    infrastructure.md
    ...
```

---

## Configuration

All paths are controlled by env vars — no config files needed:

| Var | Default | Used by |
|-----|---------|---------|
| `MEMORY_DIR` | `~/.agent-memory` | `memory-scratch`, `memory-refactor` |
| `MEMORY_DIR` | `~/.agent-memory/domains` | `memory-write` |
| `MEMORY_AGENT` | `agent` | `memory-scratch`, `memory-write` |

---

## Cost

`memory-refactor` uses `amazon.nova-micro-v1:0` by default — one of the cheapest Bedrock models.

Typical nightly run: **~$0.001** (a few hundred lines of logs → ~5k tokens input, ~500 tokens output).

---

## License

MIT
