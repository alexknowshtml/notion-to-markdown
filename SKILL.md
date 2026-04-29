---
name: notion-to-markdown
description: "Migrate a Notion export (.zip of markdown and CSV) into clean, organized markdown files. Runs a setup interview to learn the knowledge base structure, generates a .notion-migrate.yml config, then migrates content in three progressive phases — quick wins, structured content, and high-judgment items. Use when the user wants to convert a Notion export into organized markdown, mentions migrating from Notion, or needs to clean up Notion-exported files."
user-invocable: true
triggers:
  - "notion migration"
  - "migrate from notion"
  - "notion export"
  - "clean up notion"
  - "notion to markdown"
  - "convert notion pages"
  - "notion workspace migration"
  - "notion .zip export"
  - "organize notion export"
---

# Notion to Markdown Migration Skill

Migrate content from a Notion export into an organized markdown-based knowledge base using a three-phase approach with progressive autonomy.

## How It Works

Three phases migrate increasingly complex content while refining the `.notion-migrate.yml` config based on feedback.

### First Run: Setup

If no `.notion-migrate.yml` config exists, start with the setup interview:

1. Load `setup.md` and run the interview
2. Scan the user's repository for directory patterns
3. Generate `.notion-migrate.yml` from the answers
4. Proceed to Phase 1

Minimal example config:

```yaml
source_path: "./notion-export/"
organization: "hybrid"
target_paths:
  sops: "./sops/"
  templates: "./docs/templates/"
  guides: "./docs/guides/"
naming: "kebab-case"
review_mode: "trust_but_verify"
git_workflow: "per_file"
```

See `references/config-schema.md` for the full specification.

### Phase 1: Quick Wins (5-10 items)

**What gets migrated:** Templates, frameworks, raw data, simple reference docs.

**How it works:**
1. Pick the easiest items from the export — files with minimal judgment calls
2. Apply the cleanup checklist (see `references/cleanup-checklist.md`)
3. File each item using the config's target path mappings
4. **Explain every decision:** "I put this in `/docs/templates/` because your config maps templates there"
5. After the batch: present a summary and ask "Anything I should adjust?"
6. Update `.notion-migrate.yml` with any corrections

### Phase 2: Structured Content (10-20 items)

**What gets migrated:** SOPs, guides, how-tos, process docs — content that requires filing judgment.

**How it works:**
1. Make filing decisions based on config with less hand-holding
2. **Flag uncertainty:** "I filed this as an SOP, but it could also be a guide — which feels right?"
3. Show cleanup changes so the user understands what was modified
4. After the batch: review + config refinement

### Phase 3: High-Judgment Content (remainder)

**What gets migrated:** Policy docs, personal writing, identity content, IP — material that needs human review.

**How it works:**
1. Operate with higher autonomy — only flag true edge cases
2. For sensitive content (pricing, people's names, policy): always present with context and wait for approval
3. The config now has enough "case law" from Phases 1-2 to handle most decisions

## Workflow Per Item

For each file being migrated:

### 1. Read the Source File
- Notion exports live in a directory the user specifies during setup
- Files have UUID suffixes (e.g., `Meeting Notes abc123def456.md`)
- Some items have nested directories with sub-pages

### 2. Clean the Content
Apply the full cleanup checklist from `references/cleanup-checklist.md`:
- Strip Notion formatting artifacts (`<aside>` tags → blockquotes, checkbox syntax → plain bullets)
- Fix heading hierarchy (one H1, sections as H2, no skipped levels)
- Remove broken `notion.so` internal links (replace with relative links or plain text)
- Remove database property headers (Status, Created, Tags metadata blocks)
- Preserve all substantive content — never alter the author's words

**Example:**

Before (Notion export):
```markdown
# 📋 Onboarding Guide

Status: Done
Tags: process

<aside>
💡 Start here for new hires.
</aside>

- [ ] Step one overview
```

After (cleaned):
```markdown
# Onboarding Guide

> Start here for new hires.

- Step one overview
```

### 3. Decide Where to File It
Use the config's `target_paths` mappings. If uncertain:
- Phase 1: Ask the user
- Phase 2: Make a call, flag it
- Phase 3: Make a call, only flag true ambiguity

### 4. Write the Clean File
- Use the target path from config
- Follow the user's naming convention (from config)
- For multi-file sets: create a directory with an index file and navigation links

### 5. Track Progress
Update the migration tracker (if the user has one) or report status:
- What was migrated
- What was cleaned/changed
- What's next

### 6. Commit
Follow the user's git workflow preference from config:
- `per_file`: Commit after each file
- `per_batch`: Commit after each phase batch
- `manual`: Stage changes, let the user commit

## Decision Framework

See `references/decision-patterns.md` for detailed guidance on:
- What can be auto-approved vs. what needs human review
- How to handle stale references
- When to merge duplicate files
- What "content preservation" means in practice

## Config Reference

See `references/config-schema.md` for the full `.notion-migrate.yml` specification.
