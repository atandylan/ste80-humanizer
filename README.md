# ste80-humanizer

An agent skill that rewrites AI-sounding text so it reads like a careful person wrote it. It removes common AI writing habits first, then rebuilds each sentence with the structure of Simplified Technical English (ASD-STE100).

## Credit

Dodaios wrote this skill. The original is at https://github.com/Dodaios/ste80-humanizer and uses the MIT license. This repo is a republished copy. It is not my original work. I did not change the LICENSE and THIRD_PARTY_NOTICES.md files.

## What is in this repo

- `SKILL.md` has the instructions the agent follows.
- `references/` has the full rules, word swaps and a worked example.
- `scripts/ste_check.py` is a small linter for AI tells and sentence rules. It needs Python 3.8 or later and has no dependencies.

## Install

### Claude.ai

1. Download this repo as a zip file.
2. Open Customize > Skills.
3. Upload the zip file.

### Claude Code

1. Clone this repo.
2. Copy the folder to `~/.claude/skills/ste80-humanizer/`.
3. Start a new Claude Code session.

### ChatGPT

1. Download this repo as a zip file.
2. Open Skills > Create.
3. Select Upload from your computer and choose the zip file.

## Usage

The skill has three modes. Here is one example prompt for each:

1. Humanize (the default): "Humanize this paragraph: [paste text]"
2. Light mode: "Light touch only. Remove the AI stuff from this email and keep my voice: [paste text]"
3. Strict mode: "Rewrite this server migration procedure in strict STE: [paste text]"

To check a file with the linter:

```bash
python3 scripts/ste_check.py draft.md
python3 scripts/ste_check.py --strict runbook.md
python3 scripts/ste_check.py --compare original.md rewrite.md
```

The linter only shows places to check. It is not an AI detector, and it does not prove that a text follows ASD-STE100.
