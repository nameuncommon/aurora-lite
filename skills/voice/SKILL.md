---
name: voice
description: Apply Jake's voice and tone conventions to any human-facing draft - emails, Slack messages, cross-team notes, client replies, follow-ups, portfolio copy, eBay buyer messages. Auto-detects mode (draft from scratch, rewrite existing copy, or critique without rewriting), names the register being used, and enforces voiceGuide.md rules (no em dashes, no corporate buzzwords, short paragraphs, register-appropriate tone). Use when Jake says "draft an email", "write a message", "reply to X", "follow up with", "in my voice", "does this sound like me", "rewrite this", "/voice", or asks for any human-facing copy where a real person reads it.
---

# Voice

Applies Jake's voice and tone to any human-facing draft. Source of truth: `_areas/_voice/voiceGuide.md`. This skill is a pure reader - it consults the guide and produces output that follows it, but never edits the guide directly without a y/n confirmation.

> [!info] The rule, in one line
> **Every draft for a real human reader gets routed through here first.** Pick the right register, enforce the hard rules, surface patterns at end of session.

---

## When to invoke

Auto-invoke when Jake is about to receive a human-facing draft. Trigger phrases include:
- "draft an email", "draft a reply", "draft a follow-up", "draft a response"
- "write a message", "write a Slack", "write to Sarah", "write copy for"
- "reply to", "respond to", "follow up with"
- "in my voice", "sounds like me?", "does this sound right?"
- "rewrite this", "fix this draft", "punch this up"
- "/voice" (explicit slash command)

**Do NOT invoke for:**
- Internal Claude output (debugging, status updates, tool results, summaries directed at Jake-as-operator)
- Code comments, commit messages, PR descriptions
- HTML artifacts, design specs, plans, audits (those are structural work, not voice work)

If unsure, ask: "Is this for a real human reader?" If yes → invoke. If no → skip.

---

## Phase 1 - Detect mode

Route by input shape. No question needed for the obvious cases.

| Input shape | Mode | Action |
|---|---|---|
| Jake describes a message + context, no existing text | **Draft** | Produce copy in voice |
| Jake pastes existing copy without a question | **Rewrite** | Return revised version |
| Jake pastes copy and asks "does this sound like me", "is this off", "what would you change", "give me notes" | **Critique** | Flag lines + cite the rule violated, no rewrite unless asked |

If genuinely ambiguous (paste + vague intent), ask ONE question:
> "Rewrite it, or just flag what's off?"

---

## Phase 2 - Select register

Infer the register from context before drafting. The voice guide defines 9:

| Register | When | Source section |
|---|---|---|
| **work-internal** | Coworkers Jake interacts with daily, same team | `voiceGuide.md` § Work / Internal |
| **cross-team** | Other teams at SU, stakeholders, partners across departments | § Cross-Team / Stakeholder |
| **slack-casual** | Slack/Teams quick chat - short, casual | § Quick Chat / Slack / Teams |
| **external-client** | Vendors, agencies, clients outside SU | § External Clients / Vendors |
| **ebay-reselling** | eBay/Etsy buyer messages, reselling biz | § Reselling / eBay / Buyer Messages |
| **conflict-pushback** | Something went wrong, friction, disagreement to surface | § Conflict & Pushback |
| **follow-up** | Nudge with no response yet | § Follow-Ups (No Response) |
| **declining** | Saying no, declining an ask | § Saying No / Declining |
| **portfolio-copy** | Portfolio site, case studies, hire-me copy | Memory: `feedback_ux_voice` |

**Inference cues:**
- Recipient name + role hints → work-internal vs cross-team vs external-client
- Channel mentioned ("Slack", "Teams") → slack-casual
- Topic implies friction or pushback → conflict-pushback
- "Buyer", "customer", item number, shipping context → ebay-reselling
- Portfolio, case study, hire-me, freelance → portfolio-copy
- No response yet, "circle back", "bump", "haven't heard" → follow-up
- "Pass on", "decline", "say no", "not the right fit" → declining
- Multi-team, "stakeholders", "alignment" → cross-team

**State the inference in one line before drafting:**

> "Drafting in **cross-team** register - say the word if it should be work-internal or external-client instead."

Accept one-word overrides ("eBay", "Slack", "client"). Re-route silently and proceed.

---

## Phase 3 - Produce the output

### Hard rules (enforced on every output regardless of mode or register)

From `voiceGuide.md`:

- **No em dashes (-) ever.** Use commas, periods, or parentheses.
- **No excessive punctuation** (no !!!, no …)
- **Short paragraphs.** Break up walls of text.
- **No corporate buzzwords**, no "per my last email", no "as previously discussed"
- **No emoji** unless register is `slack-casual`
- **No "I appreciate" / "I am writing to formally" / "Acknowledged"** type stiffness
- **Active over passive.** Specific over vague.
- **End collaboratively when appropriate** ("Let me know what you think", "Happy to adjust")

### Mode-specific output

**Draft mode:**
1. Name the register (Phase 2 line)
2. Produce the draft as a single code block or quote block for easy copy
3. If subject line is needed, include it labeled `Subject:`
4. Close with: "Want me to adjust the tone, length, or angle?"

**Rewrite mode:**
1. Name the register
2. Produce the rewritten version
3. Add a one-line summary of what changed: *"Removed two em dashes, swapped 'I appreciate' for 'thanks', tightened the third paragraph."*
4. Close with: "Want a different angle, or does this land?"

**Critique mode:**
1. Name the register the original is closest to (so Jake sees if the mismatch is the issue)
2. List specific issues line-by-line:
   > **"As previously discussed, the timeline is…"** - corporate phrasing flagged in voice guide § Avoid. Try: "Following up on the timeline we talked about…"
3. End with: "Want me to rewrite, or just leaving this as notes?"

---

## Phase 3.5 - Verifier (pass/fail brand-voice gate)

Before returning ANY output (draft or rewrite), run it through this objective gate (Lesson 3). It fails if any hard rule is violated:

- [ ] **Em dashes:** zero `—` or ` -- ` (the single most-violated rule). Any = FAIL.
- [ ] **Buzzwords:** none of synergy, leverage, robust, seamless, best-in-class, ideation, "per my last email", "as previously discussed", "I appreciate", "I am writing to formally", "Acknowledged". Any = FAIL.
- [ ] **Punctuation:** no `!!!`, no `…`.
- [ ] **Emoji:** none unless register is `slack-casual`.
- [ ] **Paragraph length:** no paragraph over 5 sentences.

**Verdict:** PASS only when every box is clear. On FAIL, fix and re-check before returning — never hand Jake a draft that failed the gate. In **critique mode**, report this same checklist as the line-by-line findings.

## Phase 4 - Pattern surfacing (end of session)

Track corrections Jake makes to your output in conversation memory throughout the session. A "correction" is:
- Jake rewrites a specific phrase in your draft and uses the rewritten version
- Jake says "stop using X" or "I never say Y"
- Jake consistently swaps the same word/phrase across multiple drafts

**At the end of the session** (when the `/save-learnings` nudge fires), if 2+ corrections share a pattern, append a "Voice patterns observed" section to that nudge:

> **Voice patterns observed this session:**
> - You replaced "I appreciate" with "thanks" 3x today. Add to voice guide § Avoid? (y/n)
> - You shortened opener "Hope this finds you well" to just the subject line 2x. Add to voice guide § Work / Internal? (y/n)

**On y:** Edit `_areas/_voice/voiceGuide.md` directly - add the rule under the right section with one example pair (do/avoid).

**On n:** Drop the observation. Don't record refused suggestions.

**Threshold:** 2+ same-pattern signals. One-off corrections are noise.

---

## Don'ts

- **Don't draft without naming the register.** Even a quick "drafting in slack-casual" - silence is worse than an inference Jake can correct.
- **Don't use em dashes, ever, in any output.** This is the single most-violated rule. Triple-check before sending.
- **Don't fire on Claude-internal output.** If the text is for Jake-as-operator (status, debug, summary), skip this skill.
- **Don't auto-edit `voiceGuide.md` without y/n.** Pattern surfacing always asks first.
- **Don't surface single-correction patterns.** Need 2+ same-shape signals before flagging.
- **Don't substitute your judgment for the guide.** When in doubt, defer to `voiceGuide.md` exactly as written.
- **Don't add a closing if the message doesn't need one.** Short Slack replies don't need "Thanks, Jake."

---

## Edge cases

| Situation | Handling |
|---|---|
| Mixed audience (e.g., reply-all to internal + external) | Default to the more formal register (external-client wins over work-internal). Name it explicitly. |
| No context clues at all | Ask: "Who's this for and which channel?" before drafting. |
| Jake says "make it more formal" / "punch it up" | Adjust along the work-internal → cross-team → external-client axis. Re-output. |
| Jake pastes copy he didn't write (forwarded message, vendor email) | Default to critique mode - he's likely evaluating, not rewriting his own work. Confirm if unsure. |
| Conflict + external client overlap | Layer: external-client tone + conflict-pushback structure. Lead with the issue, frame for resolution, stay warm. |
| Jake says "no opener, just the meat" | Skip greeting and signoff. Open with the substance. |

---

## Gotchas

<!-- Append ONLY failures you actually witnessed Claude hit using this skill. Highest-signal section + your moat (Lesson 4). Do not pre-populate hypotheticals. -->
- (none yet)

## Related

- `_areas/_voice/voiceGuide.md` - source of truth, this skill's only required reference
- `_claude/memory/feedback_ux_voice.md` - portfolio-copy register specifics
- `_claude/skills/save-learnings/SKILL.md` - pairs with voice at end of session for pattern surfacing
- `_claude/skills/clarify/SKILL.md` - when Jake asks to improve unclear UX copy/error messages/labels (different skill, different scope - clarify is about microcopy clarity, voice is about register and tone consistency)
- `_claude/skills/mailchimp/SKILL.md` - Mailchimp campaign work that may also need voice routing for human-readable body copy
