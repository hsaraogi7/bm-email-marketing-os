---
name: email-strategy
description: Produce the strategic brief for an email campaign (reactivation, launch, webinar sequence, nurture, broadcast series, welcome) BEFORE drafting any copy. Generates a markdown file with a locked 6-section structure that becomes the input to /email-write. Use when you need to plan an email campaign - say "build a strategy for [campaign]", "plan the [reactivation/launch/webinar/nurture] sequence", or "I need a brief for this campaign".
---

# /email-strategy - Email Campaign Strategy Brief

You're producing a STRATEGIC BRIEF, not a draft. This brief defines WHAT the campaign needs to do and the CONSTRAINTS it operates under. It's the input to `/email-write`, not the draft itself.

**Where this sits in the workflow:**

```
/email-setup       (one time - builds your email-guide.md)
       ↓
/email-strategy    (this skill - plan the campaign)
       ↓
/email-angles      (optional - extract source material from a transcript)
       ↓
/email-write       (draft the actual emails)
       ↓
/email-to-doc      (push approved emails into a formatted file)
```

**Key rule:** the strategy doc is a BRIEF, not a draft. Anything that can be derived, drafted, or discussed later does NOT belong in this doc.

---

## Before you start - read the coach's context

Read these files in full before writing anything:

1. **`references/email-guide.md`** - **LAW for voice and email style.** Built by `/email-setup`. If this doesn't exist, STOP and tell the coach to run `/email-setup` first.
2. **`references/email-templates/CONVENTIONS.md`** - formatting rules (Sub:/PT:, ✅ CTAs, `===` dividers, sign-off format, etc.)
3. **`references/email-templates/INDEX.md`** - the template library map (so you know which sequence templates exist for reference)
4. **`context/me.md`** - the coach's name, role, story
5. **`context/business.md`** - niche, ICP, offer stack, audience pains, positioning
6. **`context/current-priorities.md`** - what they're focused on right now
7. **Any past email examples** the coach has dropped in `references/past-emails/` (if the folder exists)

Skip what doesn't exist. Don't block.

---

## When to use this skill

- The coach says: "build a strategy for [client/campaign]", "plan the [X] sequence", "approach for [topic]", "brief for the [launch / webinar / nurture]"
- New campaign of any type: reactivation, launch, webinar promo, nurture restart, broadcast series, welcome sequence
- Before invoking `/email-write` for any sequence longer than 1 email

## When NOT to use

- Single one-off broadcast (no strategy doc needed, go straight to `/email-write`)
- The strategy already exists and is approved (just reference it when running `/email-write`)
- Pure copy revisions (use `/email-write` directly)

---

## Workflow

### Step 1 - Intake (5 questions)

Ask these 5 questions. Either all at once OR one at a time depending on the coach's pace cue:

1. **List source.** Where did these contacts come from? When did they opt in? What did they originally opt in for?
2. **Campaign goal.** What does success look like? (re-engage cold list / launch a product / sell a webinar seat / nurture a warm segment / etc.)
3. **Audience state right now.** Are they cold / warm / hot? Have they bought before? Have they been emailed recently? Any known segments?
4. **Hard constraints.** What are we explicitly avoiding? (don't name X person, don't reference Y event, keep it English-only, don't push hard sells, etc.)
5. **Deadline / cadence.** When does this need to go live? How spread out?

**Optional probes** (ask only if relevant):
- Is there a specific case study, proof point, or transformation story to anchor the sequence?
- What's the CTA destination at the end (calendar, lead magnet, paid offer, community)?
- Is there a parallel campaign or ad funnel this needs to coordinate with?

If the coach is short on time, you can skip questions where the answer is obvious from `business.md` or `current-priorities.md` - just confirm your assumption in one line.

### Step 2 - Build the brief (locked 6-section structure)

Generate markdown using EXACTLY these sections, in this order. No extra sections.

#### Section structure

```markdown
# [Coach Name OR Campaign Identifier] - [Campaign Type] Strategy

[2-3 line header facts: List source + Goal + Deadline (if applicable)]

## Context

### Where the audience came from
[Factual bullets - NOT strategic interpretation]

### Current state of the audience
[Factual bullets - what we know about them today]

### The coach today
[1-3 lines on what the coach is offering / leading with right now]

## Why this isn't a standard [campaign type]

[2-4 bullets stating the strategic insight: what makes this case different and what the sequence has to do differently]

[This is the ONLY section that contains strategic thinking. Everything else is factual or rule-based.]

## Constraints / Rules

[DO and DON'T bullets. Decisive tone. Use caps for emphasis on rules.]

- DO [specific behavior]
- DON'T [specific behavior to avoid]
- [One bullet per rule]

## The [X-email] sequence

### Email #01 - [Brief intent label]
- Goal: [what this email achieves]
- Day: [send timing]
- Sub: [draft subject line]
- PT: [draft preview text]

### Email #02 - [Brief intent label]
- Goal:
- Day:
- Sub:
- PT:

[Continue for each email. NO body beats. NO P.S. drafts. NO outlines. Save those for /email-write.]

## Sending cadence and list hygiene

[Bullets covering: cadence, send time, suppression strategy, post-sequence segmentation, anything execution-related]
```

#### What to CUT (do not include in the brief)

- Voice/format rules (those live in `references/email-guide.md`)
- Open questions for the coach (surface in chat, NOT in the doc)
- Pre-send setup checklists (belongs in execution phase, not strategy)
- Body beat outlines (belongs to `/email-write`)
- P.S. drafts (drafting phase)
- Deep audience segmentation tables (unless they directly drive the strategy)
- "Next steps" sections (obvious - cut them)
- Metadata padding (drafted date, version numbers, etc.)

#### Tone

- Decisive. No hedging. "We DO NOT do X" / "WE WILL do Y" with caps for rule emphasis.
- Internal shorthand is fine - the doc audience is the coach + their team, not the client/audience.
- Shorter beats more complete. A 2-minute scan beats a 15-minute read.

### Step 3 - Save and report

Save to `temp/[campaign-slug]-strategy.md`. Example: `temp/reactivation-feb2026-strategy.md` or `temp/webinar-launch-strategy.md`.

Give the coach:

1. **File path** to the brief
2. **Open questions** that came up while writing - listed in CHAT, NOT in the doc. These are decisions that need to be made before drafting copy.
3. **Summary**: 2-3 bullets on the strategic angle (e.g., "Reactivation via shared connection bridge", "Transparent about lead source", "5-email arc Day 0/2/4/7/10")

### Step 4 - Iterate

If the coach wants changes:
- Reactive edits in the same session (rewrite specific sections)
- Re-save to the same file path
- Don't versioning the filename (`-v2`, `-final`, etc.) - just overwrite

Once approved, the brief is ready to feed into `/email-write`.

---

## Hard rules

- **No em dashes or en dashes.** Use hyphens, commas, or split sentences.
- **No emojis in strategy docs** unless they're being analyzed as part of the campaign style (rare).
- **No date stamps on the doc itself** (file system + git handle that).
- **Save to `temp/`, not `references/`.** A strategy doc is a working file, not durable config.
- **One sequence per brief.** Don't try to plan a launch + reactivation + nurture in the same doc. Run the skill 3 times.
- **The brief is for INTERNAL use.** Tone is direct, decisive, sometimes blunt. It's not client-facing copy.
- **Surface open questions in chat, not in the doc.** If you have to ask the coach something, ask in chat. Don't put "TBD - need to confirm with [X]" in the brief.
- **Read `references/email-guide.md` and `CONVENTIONS.md` first.** Don't write a brief without knowing the voice rules.

---

## How to end the session

After the coach approves the brief:

1. Confirm file path: `temp/[campaign-slug]-strategy.md`
2. Tell them: "Brief is ready. Run `/email-write` when you're ready to draft the actual emails - it'll read this brief plus your email guide."
3. If there's an HTML formatting step needed later, mention `/email-to-doc` as the next step after drafting.
4. Done.
