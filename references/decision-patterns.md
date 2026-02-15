# Decision Patterns

Guidelines for the judgment calls that come up during migration. These patterns help the skill make good decisions and know when to ask.

## Content Preservation

### The Core Rule

**Clean the formatting, never touch the substance.**

This means:
- Notion artifacts (aside tags, broken links, database headers) → remove
- The author's words, notes, annotations, thinking → keep everything

### Personal Notes Are Valuable

People often write notes-to-self, marginal annotations, and thinking-out-loud text in their Notion pages. These look like cruft but they represent the author's thought process. Never remove them.

If a note looks out of place in the cleaned file, leave it. The author will decide if it stays.

### Stale References

Content may reference:
- People who no longer work there
- Tools or services that have shut down
- URLs that are broken
- Processes that have changed

**How to handle:**
- Phase 1: Flag stale references and ask
- Phase 2: Fix obvious ones (dead URLs, defunct services), flag people and process changes
- Phase 3: Fix with confidence, only flag ambiguous cases

When fixing, note what was changed so the user can verify.

## Filing Decisions

### Auto-File (High Confidence)

File without asking when:
- The content type clearly matches a `target_paths` mapping
- A `learned_mappings` entry covers this exact pattern
- The file is a template or framework (low risk of misclassification)
- The file is raw data (CSV, database export, spreadsheet)

### Ask First (Low Confidence)

Pause and present context when:
- Content could fit in two or more target paths
- No mapping exists for this content type
- The file contains content from `always_review` categories
- The file combines multiple content types (e.g., a guide that's also a template)

When asking, present it as a specific choice:
> "This file is a membership pricing guide. I could file it as:
> 1. A guide in `/docs/guides/membership-pricing.md`
> 2. Reference material in `/docs/reference/pricing.md`
>
> Which fits better?"

### Merge vs. Separate

Notion exports sometimes produce multiple files that cover the same topic (different versions, duplicates from different databases, etc.).

**Merge when:**
- Two files cover the exact same content with minor variations
- One file is clearly a newer version of another
- The files were in different Notion databases but describe the same thing

**Keep separate when:**
- The files serve different purposes (a policy vs. a guide about that policy)
- They're different versions and the user might want to compare them
- You're not sure — ask

When merging, take the most complete version as the base and incorporate any unique content from the other(s).

### Source Becomes Template

Sometimes a specific document is better filed as a reusable template:
- A proposal for Company X → a proposal template
- Meeting notes from a specific meeting → a meeting notes template
- A report for Q3 2023 → a report template

**When you see this pattern:**
- Phase 1: Ask the user "This looks like it could be a reusable template. Want me to generalize it?"
- Phase 2+: If similar items have been templated before, suggest it; if this is a new pattern, ask

## Multi-File Sets

When a Notion page has sub-pages, the export creates a directory structure:

```
Guide to Onboarding abc123/
├── Guide to Onboarding abc123.md
├── Step 1 Welcome def456.md
├── Step 2 Setup ghi789.md
└── Step 3 Access jkl012.md
```

**How to handle:**
1. Create a clean directory (e.g., `docs/guides/onboarding/`)
2. Create an index file (`README.md`) with a table of contents
3. Rename files with sequential numbers (`01-welcome.md`, `02-setup.md`)
4. Add Previous/Next navigation links between files
5. Strip UUID suffixes from all filenames

## Phase Progression

### When to Move to the Next Phase

Move from Phase 1 → 2 when:
- All Phase 1 items are migrated
- The user has given at least one round of feedback
- The config has been updated with their corrections
- The user confirms they're ready for more complex content

Move from Phase 2 → 3 when:
- Phase 2 items are migrated
- The `learned_mappings` section has meaningful entries
- The user is comfortable with the skill's filing decisions
- Sensitive content items have been identified and discussed

### Adjusting Phase Assignments

If during Phase 1 you discover an item is more complex than expected:
- Move it to Phase 2 or 3
- Tell the user: "This turned out to be more complex than expected — moving it to Phase 2"

If during Phase 2+ you find a simple item that was miscategorized:
- Migrate it now
- No need to move it back to Phase 1
