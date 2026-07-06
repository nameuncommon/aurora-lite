---
name: capture
model: claude-sonnet-4-6
description: Quick-add something to the Obsidian inbox without leaving the terminal. Use mid-session when a thought pops into your head.
---

# /capture - Quick Capture to Inbox

You are adding a quick capture to Jake's Obsidian inbox. This should be FAST - under 30 seconds.

## Setup

- **Vault path:** `~/Developer/aurora-archive/`
- **Per-capture inbox:** `_inbox/` — each capture is its OWN timestamped file `_inbox/YYYY-MM-DD-HHMMSS.md`, **never** appended to a shared `brainDump.md`. This is conflict-safe sync (H4): two machines can capture at the same time and never collide on the same lines. `/morning` consolidates + clears them.

## Flow

1. Ask Jake: **"What do you want to capture?"**
2. Jake types or dictates the thought
3. Write it to a NEW per-capture file (the date runs on this machine, so it's safe):

```bash
printf '%s\n' "- The captured thought, exactly as Jake said it" \
  > ~/Developer/aurora-archive/_inbox/$(date +%Y-%m-%d-%H%M%S).md
```

4. Confirm: **"Captured. It'll be processed next `/morning`."**

## Rules

- **Do NOT ask clarifying questions.** This is raw capture - no organizing, no categorizing, no prioritizing.
- **One file per capture.** Each capture is its own `_inbox/<timestamp>.md` (conflict-safe across machines). Never append to a shared file. `/morning` merges + clears them.
- **Do NOT clean up the language.** Preserve Jake's exact words. Cleanup happens during `/morning`.
- **Be fast.** One question, one write, one confirmation. That's it.
- If Jake provides multiple items at once, put them as separate bullet lines in the SAME timestamped file.

## Gotchas

<!-- Append ONLY failures you actually witnessed Claude hit using this skill. Highest-signal section + your moat (Lesson 4). Do not pre-populate hypotheticals. -->
- (none yet)
