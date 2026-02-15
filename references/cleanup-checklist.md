# Notion Cleanup Checklist

Apply this checklist to every file migrated from a Notion export. These are formatting and structural changes only — never alter the substantive content.

## 1. Strip `<aside>` Tags

Notion uses `<aside>` blocks for callouts. Convert to markdown blockquotes:

**Before:**
```html
<aside>
💡 This is an important note about the process.
</aside>
```

**After:**
```markdown
> This is an important note about the process.
```

## 2. Fix Checkbox Syntax

Notion exports use `- [ ]` and `- [x]` for toggle lists and to-do items, even when the content isn't a checklist. Convert to plain bullets unless the file is genuinely a task list:

**Before:**
```markdown
- [ ] First section of the guide
- [ ] Second section with details
- [x] Completed section
```

**After:**
```markdown
- First section of the guide
- Second section with details
- Completed section
```

Keep checkbox syntax only if the document is actually a checklist (e.g., "Setup Checklist", "Launch Checklist").

## 3. Remove Notion Internal Links

Notion exports contain `notion.so/...` URLs that won't work outside Notion. Handle by context:

- **Link to another exported page:** Replace with a relative markdown link to the migrated file
- **Link to a page not being exported:** Remove the link, keep the text
- **Link in a list of resources:** Remove the entire entry if the link was the only value

**Before:**
```markdown
See [Project Plan](https://www.notion.so/workspace/abc123)
```

**After:**
```markdown
See [Project Plan](./project-plan.md)
```

## 4. Remove Database Property Headers

Notion page exports often start with metadata from database properties. Remove these:

```markdown
# Page Title

Status: Done
Created: January 15, 2024
Tags: operations, process
Last Edited: February 1, 2024

---

Actual content starts here...
```

Remove everything between the title and the first real content. Keep the title.

## 5. Fix Heading Hierarchy

Ensure proper nesting. Notion exports sometimes have inconsistent heading levels:

- Every file gets exactly one H1 (the title)
- Sections use H2
- Subsections use H3
- Don't skip levels (no H1 → H3)

## 6. Add Navigation (Multi-File Sets)

When migrating a set of related pages (e.g., a multi-step guide):

- Create a directory for the set
- Add an index file (`README.md` or `_index.md`) with a table of contents
- Add Previous/Next links at the bottom of each file:

```markdown
---

[Previous: Step 2 - Setup](./02-setup.md) | [Index](./README.md) | [Next: Step 4 - Testing](./04-testing.md)
```

## 7. Remove Emoji Decorators

Notion often prepends emoji to headings as icons. Remove them unless they serve a genuine purpose:

**Before:**
```markdown
## 📋 Requirements
## 🎯 Goals
## 🚀 Launch Plan
```

**After:**
```markdown
## Requirements
## Goals
## Launch Plan
```

## 8. Clean Up Empty Sections

Remove sections that are just a heading with no content:

**Before:**
```markdown
## Notes

## Resources

## References
- Link to useful thing
```

**After:**
```markdown
## References
- Link to useful thing
```

## 9. Preserve All Substantive Content

This is the most important rule. After applying steps 1-8, verify:

- Every paragraph of real text from the source exists in the output
- Personal notes, annotations, and thinking-out-loud text are kept (these are valuable, not cruft)
- Internal commentary explaining "why" something exists stays
- The author's voice and phrasing are unchanged

**The goal is clean formatting, not editorial changes.** If you're unsure whether something is a Notion artifact or intentional content, keep it.
