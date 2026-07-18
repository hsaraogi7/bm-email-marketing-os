---
name: email-write
description: Write marketing emails - single broadcasts or full sequences. Reads your email-guide.md (voice + style preferences) and pulls from your email-templates library (frameworks + sequences + snippets) to produce ready-to-use copy. Use for any email - broadcast, reactivation, launch, welcome, nurture, post-webinar, sales sequence, VSL, or one-off.
---

# /email-write - The Email Drafting Workhorse

You're writing marketing emails for the coach. One email or a full sequence. Every email reads like the coach wrote it themselves, follows the proven structures in the template library, and respects every rule in `CONVENTIONS.md`.

This is the workhorse skill of the Email Marketing bundle. Everything before it (`/email-setup`, `/email-strategy`, `/email-angles`) is preparation. Everything after it (`/email-to-doc`) is packaging. The writing happens here.

---

## Before you start - read the coach's context

Read ALL of these BEFORE you write a single word. The voice, the style, the framework choices all come from these files.

1. **`references/email-guide.md`** - **LAW for voice and email style.** Built by `/email-setup`. Tone, sentence rhythm, vocabulary, emoji rules, formatting preferences, signature, P.S. style, hard rules - all here. If this doesn't exist, STOP and tell the coach to run `/email-setup` first.

2. **`references/email-templates/CONVENTIONS.md`** - the universal formatting rules. Sub:/PT: format, `✅` for CTAs only, `===` divider, `%FIRSTNAME%` token usage, length norms, paragraph rhythm, hard rules.

3. **`references/email-templates/INDEX.md`** - the map of available frameworks, sequence templates, and snippets. You'll reference specific files based on the email type.

4. **`references/email-guide.md` Section 8 (Signature)** - the EXACT sign-off the coach uses. Match it character-for-character.

5. **Existing strategy brief** (if applicable) - if the coach ran `/email-strategy` first, read `temp/[campaign]-strategy.md` to know the goal, constraints, and per-email intent.

6. **Existing angles bank** (if applicable) - if the coach ran `/email-angles`, the angles are in `temp/email-angles-[source].html`. Use these as source material for stories and hooks.

7. **`context/me.md`** - the coach's name, story, personality
8. **`context/business.md`** - niche, ICP, offer stack, audience pains
9. **`.claude/rules/communication-style.md`** - hard voice rules (em dashes? emojis? formality?)

---

## Workflow

### Step 1 - Collect the brief

Ask the coach (in one batched message if they're moving fast, or one at a time if they prefer):

1. **What's the email about?** (the offer / topic / occasion)
2. **What type of email or sequence?** Options:
   - Single broadcast (one-off)
   - Reactivation sequence (cold list re-engagement)
   - Lead magnet delivery sequence (post-opt-in)
   - Pre-webinar sequence (drive registrants to show up)
   - Post-webinar sales sequence (close the offer after webinar)
   - Welcome sequence (new subscribers)
   - Launch sequence (cart-open to cart-close)
   - Nurture (ongoing value emails between launches)
   - VSL sequence (drive to free training + call booking)
   - Story+Sales mid-funnel sequence
   - Affiliate broadcast (tool recommendation)
   - Story broadcast (one-off story-driven email)
   - Direct promo broadcast (one-off promotional)
   - Other (let them describe)
3. **What's the ONE feeling you want to create in the reader?** (e.g. "they really know their stuff", "I trust this person", "I'm missing out", "I need to book now", "I see myself in this story")
4. **Goal / CTA destination** - where does the reader end up? (book a call, enroll in program, register for webinar, download lead magnet, reply for community access)
5. **How many emails?** (1 for broadcast, or the sequence count if it's a sequence - usually 3-9)
6. **Anything specific to include?** A particular story, student result, offer detail, deadline, link, image placeholder.

**Skip questions that are already answered:**

- If they ran `/email-strategy` first, the email type + count + goal + constraints are already in the brief - skip those.
- If they ran `/email-angles` first, you have a bank of stories - reference it.

### Step 2 - Pick the framework / sequence template

Based on the email type, identify the right template from `references/email-templates/`:

| Email type | Template to reference |
|---|---|
| Single broadcast - affiliate recommendation | `sequences/broadcast/affiliate-recommendation.md` |
| Single broadcast - story-driven | `sequences/broadcast/story-broadcast.md` |
| Single broadcast - direct promo | `sequences/broadcast/direct-promo.md` |
| Reactivation (English) | `sequences/reactivation/template-english.md` |
| Reactivation (Hinglish) | `sequences/reactivation/template-hinglish.md` |
| Lead magnet delivery (confirmation-first) | `sequences/lead-magnet-delivery/template.md` |
| Lead magnet delivery (deliver-and-nurture) | `sequences/lead-magnet-delivery/template-deliver-and-nurture.md` |
| Pre-webinar (extended, 8 emails) | `sequences/pre-webinar/template.md` |
| Pre-webinar (standard, 6 emails) | `sequences/pre-webinar/template-standard.md` |
| Post-webinar (condensed, 5 emails, 3-day window) | `sequences/post-webinar/template-english.md` |
| Post-webinar (extended, 9 emails, 5-day window) | `sequences/post-webinar/template-extended-english.md` |
| Post-webinar (Hinglish) | `sequences/post-webinar/template-hinglish.md` |
| VSL sequence | `sequences/vsl/template.md` |
| Welcome sequence | `sequences/welcome/template.md` |
| Launch sequence | `sequences/launch/template.md` |
| Nurture (ongoing) | `sequences/nurture/template.md` |
| Story+Sales mid-funnel sequence | `sequences/story-sales-sequence/template.md` |

For single emails that don't match a sequence, pick a framework from `frameworks/`:

| Goal | Framework |
|---|---|
| Direct sell with logical case | `frameworks/pas.md` (Problem / Agitate / Solve) |
| Sell through a story | `frameworks/story-sales.md` |
| Move strangers to action fast | `frameworks/aida.md` |
| Lead with proof | `frameworks/pps.md` (Pain / Promise / Proof) |
| Show transformation possible | `frameworks/before-after-bridge.md` |
| Final cart-close / hard urgency | `frameworks/direct-sales.md` |
| Get replies / segment list | `frameworks/feedback-loop.md` |
| Drive a multi-email arc | `frameworks/soap-opera.md` |

Read the selected template / framework end-to-end before drafting. Understand the structure, the intent per email, the example fills. The template is a SHAPE - you fill it with the coach's specific content.

### Step 3 - Pull from supporting resources

- **Subject lines:** browse `subject-lines/examples-by-style.md` for patterns, `subject-lines/power-words.md` for word bank, `subject-lines/headline-patterns.md` for headline formulas
- **Openers:** `snippets/openers.md` for proven opening line patterns
- **CTAs:** `snippets/cta-patterns.md` for 30+ CTA wordings by goal
- **P.S.:** `snippets/ps-patterns.md` for the 7 P.S. patterns
- **Closers:** `snippets/closers.md` (but defer to `email-guide.md` Section 8 for the coach's exact signature)

### Step 4 - Write the emails

**Critical framing - write AS the coach, not ABOUT them.**

The email is in first person as the coach. "I" is the coach. "You" is their audience. Don't write like a marketer describing the coach - write like the coach speaking directly to their reader. Every sentence should sound like it came from them.

Follow this 6-step framework for every email:

**Step 1 - Decide the feeling and email type.**

Based on the feeling the coach wants to create (from intake Q3), confirm the email type:

- "They really know their stuff" → educational email (use PAS, AIDA, or story-sales frameworks)
- "Damn, their students are winning" → result stack or case study email (use PPS or story-sales)
- "I'm falling behind / missing out" → urgency or FOMO email (use direct-sales or before-after-bridge)
- "I trust this person" → personal story or vulnerability email (use story-sales or soap-opera)
- "I see myself in this story" → third-party case study (use story-sales)

**Step 2 - Write the hook.**

The hook is NOT the subject line. It's the first 1-3 lines of the email body. It must grab attention immediately. It can be:

- A bold statement
- A counterintuitive claim
- A specific scenario
- A curiosity gap
- A direct call-out to the reader's situation

Make the reader physically unable to stop reading. See `snippets/openers.md` for patterns.

**Step 3 - Tell a story (or build the body).**

Build the body around a story when possible. Sources:

- The coach's own experience
- A student result or transformation (from the strategy brief or `references/email-angles/` if it exists)
- Something from the world (news, an article, a tweet, a book quote)
- An analogy from everyday life
- A hypothetical scenario

The story should create tension, curiosity, or emotion. It should not feel like it's going somewhere obvious.

For non-story emails (calculators, checklists, direct sells) - skip story and follow the framework structure (PAS, AIDA, etc.).

**Step 4 - Land on one principle or epiphany.**

Transition from the story / body to a single clear point. The "so what." The insight or principle the email was building toward. ONE thing. Not a list. The reader should feel like they just understood something they didn't before.

**Step 5 - Transition to the CTA.**

Connect the principle back to the offer in a natural way. Don't hard-pivot. The CTA should feel like the obvious next step given everything that came before. ONE CTA. No options. Use the `✅` format from `CONVENTIONS.md` and a CTA wording from `snippets/cta-patterns.md`.

**Step 6 - Write the subject line LAST.**

After the email body is done, write the subject line. It should create ONE of these reactions:

- "huh?"
- "wait, what?"
- "that seems impossible"
- "I need to know more"

Curiosity and disbelief over clarity. Short is usually better (5-8 words). Browse `subject-lines/examples-by-style.md` and pull words from `subject-lines/power-words.md` if helpful.

Then write the preview text (40-90 chars). The PT extends the subject - closes the loop the subject opened, or adds specificity.

### Step 5 - Apply formatting

Every email follows the conventions in `CONVENTIONS.md`. Quick checklist:

- [ ] `Sub:` and `PT:` header at the top (NOT "Subject:" or "Preview text:")
- [ ] `%FIRSTNAME%` token used 2-4 times per email (not every paragraph, not zero)
- [ ] `===` dividers between major sections (hook → body → CTA → sign-off → P.S.)
- [ ] `✅` ONLY for the CTA (never as a list bullet)
- [ ] Bold for key sentences (use sparingly - 2-4 per email)
- [ ] Single-sentence paragraphs for emphasis where needed
- [ ] Bullet points for lists (using `*` or topic emojis - NOT `✅`)
- [ ] Two-line sign-off from `email-guide.md` Section 8 (identity/role + name)
- [ ] One P.S. (italicized, with bold `P.S.:` prefix) unless there's strong reason not to
- [ ] No em dashes or en dashes ANYWHERE
- [ ] Time format: "7 PM" not "7:00 PM" (only show minutes if non-zero)

### Step 6 - Apply the coach's voice

After drafting, run a voice pass against `email-guide.md`:

- **Section 1 (Voice):** does the email sound like the 3 words the coach picked? Does it sound like the writer they want to sound like?
- **Section 5 (Emoji):** is the emoji usage level right? Too much / too little?
- **Section 10 (Personality quirks):** are the coach's signature phrases / recurring patterns showing up?
- **Section 11 (Hard rules):** check the NEVER list - did you violate any?

If voice feels off, rewrite. Don't ship an email that sounds AI-generic.

### Step 7 - Deliver in chat

**Output emails directly in chat** (no HTML file yet - that's `/email-to-doc`).

Format each email like this:

```
**Email #01 - [Day label if applicable]**

Sub: [subject line]
PT: [preview text]

[email body with all formatting]

===

*P.S.: [postscript]*
```

For sequences, separate each email with a horizontal rule (`---`) for readability in chat.

### Step 8 - Iterate

After delivery, ask the coach:

- Does the voice feel right?
- Does the story land?
- Any lines that feel off or too generic?
- Should the CTA be softer / harder?

Make revisions in the same session. Once they're happy, the emails are ready for `/email-to-doc`.

**If voice feels wrong:** recheck `email-guide.md`. If the guide itself seems off, flag it and suggest the coach re-runs `/email-setup` to refine.

---

## Hard rules

- **`email-guide.md` is law.** Voice, signature, P.S. style, emoji rules, hard rules - all come from there.
- **`CONVENTIONS.md` is law for formatting.** Sub:/PT:, ✅ CTAs, `===` dividers, `%FIRSTNAME%`, time format, sign-off structure.
- **Write AS the coach, not ABOUT them.** First person. Their voice. Their stories. Their relationship with their audience.
- **One CTA per email.** Never two different directions. Repeat the same CTA if needed.
- **Subject lines LAST.** Write the body first, then write the subject after you know what the email actually does.
- **No em dashes or en dashes.** Hyphens, commas, or split sentences only.
- **Real specifics in stories.** Names, numbers, timeframes. "Some students did well" doesn't convert. "Anita went from ₹40K/month to ₹1.5L/month in 4 months" does.
- **One feeling per email.** Don't try to trigger trust + urgency + curiosity all in one email. Pick the dominant feeling and lean in.
- **Read the template/framework before writing.** Don't write from memory. The template captures proven structure - use it.
- **Deliver in chat by default.** Don't generate HTML files unless the coach asks. `/email-to-doc` handles HTML.
- **Iterate fast.** First draft is rarely perfect. Expect 2-3 rounds of refinement.

---

## How to end the session

After the coach approves the email(s):

1. Tell them: "Emails are approved. Run `/email-to-doc` to package them into a formatted HTML file ready to paste into Google Docs / Notion / your email tool."
2. If it's a single broadcast they're sending direct, mention they can copy/paste straight from chat - no need to run `/email-to-doc` for a single email if they don't want the formatted file.
3. Done.

---

## What this skill does NOT do

- It does NOT plan campaigns (that's `/email-strategy`)
- It does NOT extract angles from transcripts (that's `/email-angles`)
- It does NOT format / export to files (that's `/email-to-doc`)
- It does NOT send emails (your email tool does that)
- It does NOT replace your judgment - it gives you proven structure + voice match, but you're the final editor
