# isaac-email-scorer

Scores emails from `isaac-email-fetcher` output using a local Ollama model (`qwen2.5:3b`). Important emails are starred and labeled "Isaac's Picks" in Gmail.

Part of the [Isaac](https://github.com/yourusername/isaac-core) project.

---

## Prerequisites

- `isaac-email-fetcher` set up and run at least once (scorer shares its OAuth token)
- [Ollama](https://ollama.com) installed and running
- `qwen2.5:3b` pulled: `ollama pull qwen2.5:3b`

Both repos must live in the same parent directory:
```
Documents/
├── isaac-email-fetcher/
└── isaac-email-scorer/
```

## Quick Start

```bash
# Clone the repo
git clone https://github.com/yourusername/isaac-email-scorer
cd isaac-email-scorer

# Run setup (installs deps, checks Ollama, installs cron)
bash scripts/setup.sh

# Manual run
bash scripts/run.sh
```

---

## Scoring Criteria

An email is flagged as important if it matches any of:

1. From a professor, academic staff, TA, or university administration
2. Contains a deadline, due date, or action item
3. From a real person (not a newsletter or automated system)
4. Related to internships, jobs, or career opportunities

---

## How It Works

```
isaac-email-fetcher/output/emails_*.md   ← latest file auto-detected
        ↓
score_emails.py parses each email
        ↓
qwen2.5:3b via Ollama scores each one
        ↓
Important → starred + "Isaac's Picks" label in Gmail
        ↓
output/scored_YYYY-MM-DD_HH-MM.md
```

---

## File Structure

```
isaac-email-scorer/
├── docs/
│   ├── ROADMAP.md
│   └── INSTRUCTIONS.md
├── scripts/
│   ├── score_emails.py     ← core scoring logic
│   ├── run.sh              ← runner with logging
│   └── setup.sh            ← one-time setup + cron installer
├── output/                 ← scoring results (gitignored)
├── logs/                   ← run logs (gitignored)
├── README.md
└── .gitignore
```
