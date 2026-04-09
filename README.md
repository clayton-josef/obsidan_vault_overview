# Personal Knowledge Base — Obsidian Vault

A structured, Git-backed personal knowledge base built with [Obsidian](https://obsidian.md/), featuring an automated AI conversation ingestion pipeline and a consistent note taxonomy spanning technical projects, daily work, and professional development.

---

## Highlights

- **2,000+ imported AI conversations** from Claude and ChatGPT, automatically converted to structured Markdown with frontmatter
- **Automated sync pipeline** using Python, LangGraph, and Watchdog — watches for new sessions, extracts key decisions, commits, and pushes to GitHub with zero manual steps
- **Decision extraction** — regex-based heuristics pull architectural and project decisions from Claude Code sessions into a dedicated decisions layer
- **Consistent note taxonomy** across topics: ML/AI, cloud infrastructure, finance, logistics, cybersecurity, and career

---

## Repository Structure

```
obsidian_vault/
├── AI-Brain/
│   ├── 00 System/              # Vault-wide configuration and templates
│   ├── 01 Conversations/       # Imported AI conversations (Claude + ChatGPT)
│   │   ├── ChatGPT/            # 2,058 conversations (Feb 2023 – present)
│   │   └── Claude Code/        # Session-level imports per project
│   ├── 02 Decisions/           # Auto-extracted decisions from AI sessions
│   ├── 02 Entities/            # People, projects, and organizations
│   ├── 03 Indexes/             # Navigation and topic index notes
│   ├── 04 Reports/             # Dashboards and timelines
│   └── 99 Meta/                # Conventions, schemas, and templates
├── Daily Notes/                # Daily journaling and planning
├── Personal/                   # Personal notes and references
├── Work/                       # Professional and project notes
└── scripts/
    └── sync_pipeline.py        # Automated ingestion pipeline
```

---

## Sync Pipeline

`scripts/sync_pipeline.py` is a LangGraph-powered pipeline that runs continuously (or on-demand) to keep the vault current with Claude Code session output.

**Pipeline stages:**

```
Watch ~/.claude/projects/
↓
Detect new/changed JSONL sessions
↓
Convert → structured Markdown with YAML frontmatter
↓
Extract decisions (regex heuristics)
↓
Git commit + push
```

**Tech stack:** Python · LangGraph · Watchdog · Git

**Run modes:**
```bash
# Continuous (watches for new sessions)
python scripts/sync_pipeline.py

# One-shot
python scripts/sync_pipeline.py --once
```

## Note Schema

Every imported AI conversation uses standardized frontmatter for consistent filtering and search inside Obsidian:

```yaml
---
title: "Conversation title"
source: claude | chatgpt
conversation_id: <uuid>
created: <ISO8601>
updated: <ISO8601>
tags:
  - ai-brain
  - conversation
projects: [PACE, Homelab, ...]
topics:
  - Machine Learning
  - Networking
  - Finance
  - ...
category: imported-conversation
---
```

## Active Projects Tracked

| Project | Description |
|---------|-------------|
| PACE | Predictive Accessorial Cost Detection Engine — ML platform for freight & logistics cost modeling |
| Homelab | Self-hosted Proxmox cluster with monitoring, DNS filtering, and NAS |

## Topics Covered

Machine Learning · Data Science · Python · Cloud Infrastructure · Cybersecurity · Networking · DevOps · Finance · Logistics · Career · APIs · Homelab · Education · Business

## Usage

Clone and open the repository root as an Obsidian vault:

```bash
git clone https://github.com/clayton-josef/obsidan_vault.git
# Open the cloned folder as a vault in Obsidian
```

The AI-Brain/ subfolder can also be opened independently as a focused vault.
