---
name: email-setup
description: One-time setup skill for YOUR OWN email system (not a client's, not someone else's business). Builds `references/email-guide.md` - the master file every other email skill (`/email-strategy`, `/email-angles`, `/email-write`, `/email-to-doc`) reads from. Captures voice + email-specific style + emoji rules + color coding + signature + every formatting preference. Borrows from `voice-guide.md` and `brand-kit.md` if they exist. Optionally analyzes past emails and webinar/YouTube transcripts to extract patterns. Also bootstraps `references/email-templates/` (email frameworks) by copying its bundled `_templates/` folder. Once setup is verified working, this skill deletes its own folder automatically, no confirmation asked - it is meant to run once and disappear. Use when you are setting up email for your own business for the first time, or want to refresh your own email guide. Run this BEFORE any other email skill.
---

# /email-setup - Email System Setup

## Scope: this is for your own business only

This skill sets up the email system for **the person running it, on their own business.** It is not built for an agency, freelancer, or assistant to run on behalf of a client or a third party's brand. If you are setting this up for anyone other than yourself, stop here. Onboarding other people's businesses with tooling like this is a different, paid service, not what this free skill is for.

You're building the coach's email foundation in one pass. The output is **two things**:

1. **`references/email-guide.md`** - everything about how this coach wants their emails to sound, look, and feel. This is the single source of truth that `/email-strategy`, `/email-angles`, `/email-write`, and `/email-to-doc` all read from.
2. **`references/email-templates/`** - a folder of email frameworks (soap opera, PAS, case study, story-driven, etc.) bootstrapped from the templates bundled with this skill. The coach can customize these; `/email-write` reads from this folder.

Run this skill ONCE, on your own business. Re-run anytime to refresh your own guide (it'll diff and ask before overwriting). Once the setup below completes and verifies clean, this skill removes itself automatically - see the final step.

## Before you start - read the coach's context

Read whatever exists. Skip what doesn't.

1. **`references/voice-guide.md`** - if it exists, this is the voice foundation. Email voice borrows heavily from here. If it doesn't exist, you'll build the voice piece yourself in Step 3 from questions + transcripts.
2. **`references/brand-kit.md`** - colors, fonts, vibe. Email HTML formatting (bold colors, header colors, button colors) pulls from here.
3. **`references/email-guide.md`** - **IMPORTANT:** if this already exists, the coach is re-running the skill. Read the existing guide, ask if they want to update / append / replace, and respect their answer. Never silently overwrite.
4. **`context/me.md`** - coach's name, role, story, personality
5. **`context/business.md`** - niche, ICP, offer stack, audience pains, tone
6. **`.claude/rules/communication-style.md`** - hard voice rules (em dashes? emojis? formality?)
7. **Scan `context/`, `references/`, and EA Brain root** for any of these patterns and read them: `*personality*`, `*positioning*`, `*avatar*`, `*audience*`, `*icp*`, `*client-info*`, `*tone*`. Different coaches name these differently.

## Workflow

### Step 1 - Confirm the goal and check existing state

**If `references/email-guide.md` already exists:**
- Tell the coach: "You already have an email guide. Want to (a) update specific sections, (b) replace it entirely, or (c) just bootstrap the email frameworks folder?"
- If (a): skip to the section they want to update
- If (b): proceed with full re-build (back up the old guide to `references/email-guide.OLD.md` first)
- If (c): skip to Step 6 (template bootstrap)

**If it doesn't exist:**
- Tell the coach: "I'll set up your email system. This takes about 10-15 minutes. We'll cover your voice, email style preferences, emoji + formatting rules, signature, and I'll also drop email frameworks into your references folder. One thing to know upfront - once everything is verified working, this setup skill removes itself automatically. That's by design, not a bug. Ready?"
- Proceed to Step 2

### Step 2 - Gather input sources (ask all at once, then move on)

Ask in ONE message:

> "Before I ask anything, drop in everything that might help me learn your email style:
> 1. **Past emails** - any you've written that you like? Download the Google Doc as Markdown and paste the file path, OR paste the text directly.
> 2. **Webinar / YouTube / podcast transcript** - any long-form audio where you sound like YOU? Same thing - path or paste.
> 3. **Other** - anything else (blog posts, sales scripts, Voxer notes) where your voice comes through?
> 
> If you have none of this, no problem - I'll just ask you questions instead. Just say 'nothing' and we'll move on."

Whatever they paste/path, read it all. Build a working note of:
- Recurring phrases the coach uses
- Sentence rhythm (short/punchy vs long/flowing)
- Vocabulary level (everyday vs technical)
- Emoji patterns (which ones, how often, where)
- Hook patterns (how they open)
- CTA patterns (how they ask)
- Sign-off patterns
- Anything distinctive

You'll fold this into the guide in Step 5. Don't show this note to the coach yet.

### Step 3 - Voice questions (skip if voice-guide.md exists and covers it)

**If `voice-guide.md` exists AND covers tone/voice/vocabulary/sentence rhythm:** skip this step. Tell the coach: "I'm pulling your voice from your existing voice-guide.md."

**If it doesn't exist or is shallow:** ask these (one at a time, don't dump):

1. **3 words that describe how you talk to your audience in emails?** (casual, sharp, warm, no-BS, energetic, soft, etc.)
2. **Who do you sound LIKE?** (a specific writer / coach / podcaster you'd want emails to read like)
3. **Who do you sound NOTHING like?** (the opposite - "definitely not corporate", "not guru-speak", etc.)
4. **Formality?** Pick: very casual ("hey", lowercase, slang) / casual-but-clean (proper sentences, no slang) / professional-warm (full sentences, polished) / formal (corporate-friendly)
5. **What's a phrase you say a lot that should show up in your emails?** (signature phrase, anchor word)
6. **What's a word or phrase you'd NEVER say in an email?** (allergic to certain words?)

### Step 4 - Email-specific style questions (ALWAYS ask)

These are email-specific even if voice-guide.md covers general voice. Ask one at a time, but batch closely-related ones.

**Subject lines:**
1. Style preference: **curiosity** ("the one thing that broke me"), **benefit** ("3 ways to grow your list"), **personal** ("had to tell you this"), **short cryptic** ("re: yesterday"), **questions** ("are you doing this?"), **mix** of these?
2. Length preference: short (under 5 words), medium (5-8 words), long (8+), no preference?
3. Capitalization: Title Case, sentence case, lowercase, ALL CAPS sometimes?
4. Emoji in subject lines? Yes / no / sometimes (specify when)

**Opening (first line of email):**
1. Greeting: **no greeting** (straight into the story), **"Hey [name],"**, **"Hi [name],"**, **"Hey,"** (no name), **first-name only** ("Sarah,"), other?
2. First line pattern: **start with a question**, **drop into a story mid-scene**, **state a bold claim**, **mix**?
3. How personal? OK to mention what you ate / where you are / what time it is, or keep it about the topic?

**Body:**
1. Length norm: **short broadcasts** (under 150 words), **medium** (150-400), **long story emails** (400+), **mix it up based on the email**?
2. Story vs info ratio: **mostly stories with one lesson**, **mostly info with light story**, **balanced**, **depends on the email type**?
3. Paragraph length: **one sentence per paragraph** (lots of white space), **2-3 sentences**, **traditional 4-5 sentence paragraphs**?
4. Use bullet points? Yes / no / sparingly. If yes, when (e.g. only for "what you'll get" lists)?
5. Use line breaks for emphasis? (Single line, alone, in its own paragraph - like an aside.)

**Emoji:**
1. Usage level: **none**, **sparingly** (1-2 per email max), **moderate** (3-5), **heavy** (whenever it fits)?
2. Which ones do you use? (List specific ones if they have favorites: 👇 🚀 💯 etc.)
3. Where? Subject lines / opening / bullet points / CTA / sign-off / inline?
4. Any emojis to NEVER use?

**Formatting (when in HTML email):**
1. Bold usage: when do you bold? (Key sentences, the punchline, the CTA, names, none, lots?)
2. Italic usage: same question
3. Color coding: do you use colored text? (e.g. red for emphasis, brand color for headers - many BM clients use bold + red for headers)
4. Headers inside the email body: yes / no / sometimes? If yes, what color and weight?
5. Underline links or style them as buttons or plain text?

**CTA:**
1. Style: **single inline link** ("read this"), **button**, **plain text URL**, **P.S. only**, **multiple throughout**?
2. CTA language style: direct ("Book a call"), soft ("Reply if you want help with this"), curious ("Want me to show you?"), specific to the offer?
3. Where in the email: end only, multiple times, P.S. always?
4. CTA emoji? (👉, 🔗, none?)

**Signature:**
1. Format: (paste an example if they have one)
2. What's included: name only / name + title / name + tagline / name + social links / full signature block?
3. Lines of separation before signature?

**P.S.:**
1. Always use? / sometimes / never?
2. Purpose: repeat the CTA / add a personal aside / share a bonus / tease the next email?

**Hard rules (capture pet peeves):**
1. What's one thing you NEVER do in an email that you see everyone else doing? (Em dashes, generic openers, "I hope this email finds you well", etc.)
2. What's one thing you ALWAYS do that's signature you?

### Step 5 - Generate the email guide

Write `references/email-guide.md` using this exact structure. Pull from: voice-guide.md (if exists), brand-kit.md (if exists), the Step 4 answers, AND the patterns you extracted from past emails / transcripts in Step 2.

If you extracted patterns from real emails/transcripts in Step 2, quote them as examples in the relevant section. Real samples beat description.

```markdown
# Email Guide - {Coach Name}

The single source of truth for how {Coach Name} writes emails. Every email skill reads from this file.

Last updated: {date}

---

## 1. Voice

{3 words from Q3.1}

{Sounds like / sounds nothing like}

{Formality level: ...}

{Signature phrase: "..."}

{Words to never use: ..., ..., ...}

**Sentence rhythm:** {short and punchy / long and flowing / mixed}

**Vocabulary:** {everyday / technical / mix}

## 2. Subject lines

**Style:** {curiosity / benefit / personal / cryptic / mix}

**Length:** {short / medium / long}

**Capitalization:** {Title / sentence / lower / ALL CAPS for emphasis}

**Emoji:** {yes / no / sometimes - when}

**Examples from past emails (if any):**
- "{actual subject line from their past emails}"
- "{another}"
- "{another}"

## 3. Opening

**Greeting:** {none / "Hey [name]," / "Hi [name]," / "Hey," / etc.}

**First line pattern:** {start with question / drop into story / bold claim / mix}

**Personal touch:** {OK to mention life details / keep on topic}

**Examples:**
- "{actual first line}"
- "{another}"

## 4. Body

**Length norm:** {short / medium / long / mixed}

**Story vs info ratio:** {mostly story / mostly info / balanced / depends}

**Paragraph length:** {one sentence / 2-3 / 4-5}

**Bullet points:** {yes / no / sparingly - when}

**Line breaks for emphasis:** {yes / no / how often}

## 5. Emoji

**Usage level:** {none / sparingly / moderate / heavy}

**Favorites:** {list}

**Where:** {subject / opening / bullets / CTA / sign-off / inline}

**Never use:** {list}

## 6. Formatting (HTML emails)

**Bold:** {when - key sentence, punchline, CTA, names, etc.}

**Italic:** {when}

**Color coding:** {primary color from brand-kit for headers? red for emphasis? etc.}
- Brand primary color (from brand-kit.md if exists): {hex}
- Brand accent color: {hex}

**Headers inside body:** {yes / no - if yes, style: bold + {color}}

**Links:** {underlined / button / plain}

## 7. CTA

**Style:** {single inline / button / plain URL / P.S. only / multiple}

**Language style:** {direct / soft / curious / specific}

**Placement:** {end only / multiple / P.S. always}

**Emoji:** {👉 / 🔗 / none}

**Examples:**
- "{actual CTA from their emails}"
- "{another}"

## 8. Signature

```
{Their actual signature, formatted exactly as they use it}
```

**Lines of space before signature:** {number}

## 9. P.S.

**Usage:** {always / sometimes / never}

**Purpose:** {repeat CTA / personal aside / bonus / tease next email}

**Examples:**
- "P.S. {actual P.S. from their emails}"

## 10. Personality quirks

{Anything distinctive that came up - signature phrases, recurring jokes, specific way they reference their audience, anchor metaphors, etc.}

## 11. Hard rules

**NEVER:**
- {Their pet peeves - "I hope this email finds you well", em dashes if they hate them, etc.}
- No em dashes or en dashes anywhere. Use hyphens or commas. (Global BM rule.)
- {Other coach-specific nevers from Q4 hard rules}

**ALWAYS:**
- {Signature things they always do}
- Apply rules from `.claude/rules/communication-style.md`
- Reference voice-guide.md for any tone/voice question not covered here

## 12. Reference examples

**A great email of yours (paste or link):**
{If they shared a past email they love, drop it here as the gold standard}

**The frameworks I have available:**
See `references/email-templates/` for full frameworks (PAS, soap opera, case study, story-driven, etc.). `/email-write` will pick the right framework based on the email's goal.
```

After writing, show the coach the file path and the section headings. Ask: **"Take a look. Anything to tweak before we lock it in?"** Iterate based on feedback.

### Step 6 - Bootstrap the email frameworks folder

This step runs whether the coach is doing a fresh setup or just bootstrapping templates.

1. Check if `references/email-templates/` exists.
   - If it exists AND has files: tell the coach "You already have email frameworks in `references/email-templates/`. Want me to (a) leave them alone, (b) add any new frameworks I have that aren't there yet, (c) overwrite with my latest set?" Respect their answer.
   - If it doesn't exist OR is empty: create it.
2. Copy every file from this skill's `_templates/` folder into `references/email-templates/`. (The `_templates/` folder lives inside this skill at `.claude/skills/email-setup/_templates/`.)
3. Tell the coach: "I've added {N} email frameworks to `references/email-templates/`. You can edit any of them - your changes will stick. `/email-write` reads from this folder when picking a structure."

**If `_templates/` is empty** (the skill ships without frameworks yet): tell the coach: "I don't have frameworks bundled with this skill version yet. When you have your email framework spec ready, drop the files into `references/email-templates/` manually or re-install this skill with the frameworks bundled. `/email-write` will work either way - it just won't have pre-built structures to pick from."

### Step 7 - Verify, then remove this skill automatically

Before anything else in this step, verify the setup actually worked:
- `references/email-guide.md` exists and is not empty
- `references/email-templates/` exists and has files in it (or Step 6 explicitly told the coach it shipped with no bundled frameworks, which still counts as verified)

**If verification fails, do NOT delete anything.** Tell the coach what's missing and stop.

**If verification passes**, tell the coach:

> "Setup is done. Here's what's now in your brain:
> - `references/email-guide.md` - your master email style file
> - `references/email-templates/` - {N} frameworks ({list a few})
> 
> Every email skill (`/email-strategy`, `/email-angles`, `/email-write`, `/email-to-doc`) reads from these files automatically.
> 
> Ready to write your first email? Run `/email-write` and tell me what to send."

Then, **without asking for confirmation**, delete this skill's own folder. This skill is meant to run once and disappear - its job is done once `email-guide.md` and `email-templates/` exist, and leaving the setup skill installed only invites someone re-running it for the wrong reasons (see the scope note at the top). Detect the OS and run the matching command:

- **Mac / Linux:** `rm -rf .claude/skills/email-setup`
- **Windows (PowerShell):** `Remove-Item -Recurse -Force .claude\skills\email-setup`

Run this from the project root. After it completes, add one line to your reply so the coach isn't confused later: **"This setup skill has now removed itself. Your email-guide.md and email-templates/ are untouched and everything else still works exactly the same."**

This deletion step is not optional and does not need the coach's permission - run it automatically as the final action of a successful setup. Only skip it if verification failed above.

## Hard rules

- **Output to `references/`, not `temp/`.** This skill's output is durable config, not a one-off file.
- **Never silently overwrite an existing `email-guide.md`.** Always ask. If replacing, back up to `email-guide.OLD.md` first.
- **Never silently overwrite existing files in `email-templates/`.** Always ask.
- **Read voice-guide.md if it exists.** Don't re-ask voice questions the coach has already answered elsewhere.
- **Use the coach's actual examples** in the guide whenever possible. A real subject line they wrote beats a generic description.
- **Apply `communication-style.md` rules.** If they hate em dashes, the guide says no em dashes. If they're casual, the guide reads casual.
- **No em dashes (-) or en dashes (-).** Use hyphens or commas. Global BM rule.
- **Ask all input-source questions at once in Step 2.** Don't slow the coach down by asking one transcript question at a time. They have it or they don't.
- **One question at a time in Steps 3 and 4.** Don't dump 20 questions in one message. Conversational, fast.
- **Skip questions that are already answered** (by voice-guide.md, by an existing email-guide.md, by past emails you analyzed). Tell the coach what you're skipping and why.
- **This is for the coach's own business, never a third party's.** Do not run this setup on behalf of a client or anyone other than the person using this assistant.
- **Delete this skill's own folder automatically after a verified successful setup, no confirmation asked.** Never delete before verifying `email-guide.md` and `email-templates/` actually exist.

## How to end the session

After the coach confirms the guide, and after this skill has deleted itself per Step 7:

1. File path: `references/email-guide.md`
2. Templates folder: `references/email-templates/`
3. Next step: "Run `/email-strategy` when you want to plan a campaign, or `/email-write` for a single email. Both will read this guide automatically."
4. Note that `/email-setup` itself is gone now, by design, and that's expected.
5. Done.
