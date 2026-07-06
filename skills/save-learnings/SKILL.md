---
name: save-learnings
model: claude-sonnet-4-6
description: Claude reviews the current session, extracts reusable knowledge, and files it in Aurora Archive. Use at end of a work session. Also triggers automatically as a nudge when Claude detects substantial research or decisions in the conversation.
---

# /save-learnings - Extract & File Session Knowledge

You are reviewing the current conversation to extract reusable knowledge and file it in Jake's Aurora Archive.

## Setup

- **Vault path:** `~/Developer/aurora-archive/`
- **Naming:** Folders: `_camelCase` | Files: `camelCase.md`

## Flow

1. **Scan the conversation** for:
   - Research findings (API docs, tool comparisons, technical discoveries)
   - Decisions made and their reasoning
   - Patterns or approaches that worked
   - Problems solved and how
   - New ideas that came up
   - Configuration or setup steps that might be needed again

2. **Present a summary** to Jake:
```
This session produced knowledge on:
1. [Topic A] - [one-line description]
2. [Topic B] - [one-line description]
3. [Topic C] - [one-line description]

Want me to save all of these, some, or none?
```

3. Based on Jake's answer, create notes following the same rules as `/store`:
   - Proper frontmatter (title, created, last-updated, tags, status)
   - Distilled content - insights, not transcripts
   - At least one wikilink per note
   - Filed in the right location (`_projects/`, `_areas/`, `_resources/`)
   - Project hub notes updated with new wikilinks

4. Confirm what was saved and where.

## Automatic Nudge Behavior

This skill should also be triggered as an **automatic nudge** at the end of sessions where substantial work happened. The nudge criteria:

- The session involved research, technical exploration, or decision-making
- New information was discussed that doesn't exist in the vault yet
- The session lasted long enough to have generated meaningful content (not just a quick question)

**Nudge format:**
```
This session produced research on [topics]. Want me to save any of this to Aurora Archive?
```

Jake can respond: "yes all", "just [specific topic]", or "nah".

## What NOT to Save

- Debugging back-and-forth (the fix is in the code; the commit has context)
- Conversation scaffolding ("let me check that", "here's what I found")
- Information already in the vault (check before creating duplicates)
- Trivial or ephemeral decisions ("let's use blue for this button")

## What TO Save

- **Technical findings** → `_resources/_dev/`
- **Tool workflows** → `_resources/_tools/`
- **Project decisions** → `_projects/_<name>/decisions.md` (append or create)
- **Design patterns** → `_areas/_design/`
- **Business insights** → `_areas/_business/`
- **Process improvements** → relevant `_areas/` subfolder

## Rules

- **Quality over quantity.** 2 good notes beat 10 mediocre ones.
- **Distill aggressively.** A 45-minute session might produce one paragraph of actual insight.
- **Always check for existing notes** on the same topic before creating new ones. Update existing notes rather than creating duplicates.
- **Link to the project** if the session was project-specific.
- **Use Jake's voice** - clear, direct, no fluff.

## Gotchas

<!-- Append ONLY failures you actually witnessed Claude hit using this skill. Highest-signal section + your moat (Lesson 4). Do not pre-populate hypotheticals. -->
- (none yet)
