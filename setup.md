# Setup Interview

Run this interview on first use (when no `.notion-migrate.yml` exists) to understand the user's knowledge base and generate their config.

## Step 1: Scan the Repository

Before asking questions, scan the user's repo to understand what's already there:

```
# Find directory structure (top 3 levels)
find . -type d -maxdepth 3 -not -path './.git/*' -not -path './node_modules/*'

# Find markdown files to understand naming patterns
find . -name "*.md" -maxdepth 3 -not -path './.git/*' | head -30

# Check for existing organizational patterns
ls -la docs/ sops/ knowledge/ content/ wiki/ notes/ 2>/dev/null
```

Use what you find to pre-fill sensible defaults in the questions below.

## Step 2: Locate the Notion Export

Ask the user:

> **Where is your Notion export?**
> I need the path to the directory containing your exported Notion files.
> (Usually a folder with markdown files that have long UUID suffixes in their names)

Verify the path exists and contains Notion-style files (look for UUID suffixes like `Page Name abc123def456.md`).

Count the total files to give the user a sense of scope:
- Under 20 files: "Small export — we can probably do this in one or two sessions"
- 20-50 files: "Medium export — the phased approach will help keep this organized"
- 50+ files: "Large export — phased migration will be important for quality"

## Step 3: Understand Their Structure

Ask these questions **one at a time**, using scan results to suggest defaults:

### Question 1: Content Organization
> **How do you organize your knowledge base?**
> Based on what I see in your repo, it looks like you use [describe what you found].
>
> Options:
> - **By type** (docs/, sops/, templates/, etc.)
> - **By topic/project** (project-a/, project-b/, etc.)
> - **Hybrid** (top-level by type, sub-folders by topic)
> - **I don't have a system yet** — I'll help you set one up

If they don't have a system, suggest a starter structure based on what's in their Notion export. Keep it simple — 3-5 top-level directories max.

### Question 2: Target Paths
> **Where should different types of content go?**
> I'll map each content type to a directory. Based on your structure, here's what I'd suggest:
>
> - SOPs/processes → `[suggested path]`
> - Templates/frameworks → `[suggested path]`
> - Guides/how-tos → `[suggested path]`
> - Reference docs → `[suggested path]`
> - Archive/historical → `[suggested path]`
>
> Adjust any of these, or say "looks good."

### Question 3: Naming Convention
> **What naming convention do you use for files?**
>
> Looking at your existing files, it seems like you use [detected pattern].
>
> - `kebab-case` (my-document-name.md)
> - `snake_case` (my_document_name.md)
> - `Title Case` (My Document Name.md)
> - `camelCase` (myDocumentName.md)

### Question 4: Review Preferences
> **How much oversight do you want during migration?**
>
> - **Review everything** — Show me each file before committing
> - **Trust but verify** — Auto-migrate simple items, flag anything with judgment calls
> - **Full auto** — Migrate everything, I'll review the git history after

### Question 5: Content Sensitivity
> **Any content types that always need your review?**
> Common examples: anything with pricing, people's names, legal/policy content, your personal writing.
>
> List any categories where I should always pause and ask before filing.

### Question 6: Git Workflow
> **How should I handle git commits during migration?**
>
> - **Per file** — One commit per migrated file (easiest to review/revert)
> - **Per batch** — One commit per phase batch
> - **Manual** — I'll stage changes, you commit when ready

## Step 3: Generate Config

Take the answers and generate `.notion-migrate.yml` in the repo root. Use the template from `templates/.notion-migrate.yml` as the starting structure.

Present the generated config to the user:

> Here's your migration config. This will guide all future migration decisions.
> I'll update it as we go based on your feedback.
>
> [show config]
>
> Ready to start Phase 1?

## Step 4: Create Migration Inventory

Scan the Notion export and create a categorized inventory:

1. List all files with their likely content type (template, SOP, guide, reference, etc.)
2. Sort by migration difficulty (simple → complex)
3. Group into the three phases:
   - Phase 1: Quick wins (templates, raw data, simple reference)
   - Phase 2: Structured content (SOPs, guides, processes)
   - Phase 3: High-judgment (policies, personal writing, identity content)
4. Present the inventory with counts per phase

Save this as `.notion-migrate-inventory.md` for tracking progress.
