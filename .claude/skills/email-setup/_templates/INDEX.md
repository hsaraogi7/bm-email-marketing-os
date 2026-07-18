# Email Templates Library Index

The complete map of what's in this folder. Read this first to find what you need.

After `/email-setup` runs, this entire folder structure gets copied to your EA Brain at `references/email-templates/`. You own the files there - edit them, customize them, add your own. Your edits stick.

---

## Folder structure

```
email-templates/
├── INDEX.md                                ← you are here
├── CONVENTIONS.md                          ← formatting bible (read this first)
│
├── frameworks/                             ← email SHAPES (reusable structures)
│   ├── pas.md                              Problem / Agitate / Solve
│   ├── soap-opera.md                       Open loop sequences (3-5 emails)
│   ├── story-sales.md                      Personal story → lesson → soft offer
│   ├── aida.md                             Attention / Interest / Desire / Action
│   ├── pps.md                              Pain / Promise / Proof
│   ├── before-after-bridge.md              Where you are / could be / how to get there
│   ├── direct-sales.md                     No-frills cart-close / urgency emails
│   └── feedback-loop.md                    Engagement / segmentation questions
│
├── sequences/                              ← FULL SEQUENCES with email-by-email structure
│   ├── reactivation/
│   │   ├── template-english.md             5 emails to wake up a cold list
│   │   └── template-hinglish.md            Same structure, Hinglish version
│   ├── lead-magnet-delivery/
│   │   ├── template.md                     3 emails: test → re-prompt → welcome (confirmation-first)
│   │   └── template-deliver-and-nurture.md 4 emails: deliver → check-in → social proof → webinar invite
│   ├── pre-webinar/
│   │   ├── template.md                     8 emails extended: hype + mindset + engagement + day-of cycle
│   │   └── template-standard.md            6 emails minimum-viable: welcome → reminders → LIVE
│   ├── post-webinar/
│   │   ├── template-english.md             5 emails condensed (3-day cart window)
│   │   ├── template-extended-english.md    9 emails extended (5-day cart window)
│   │   └── template-hinglish.md            5 emails condensed, Hinglish version
│   ├── story-sales-sequence/
│   │   └── template.md                     5-email mid-funnel sales arc with SPEAR close
│   ├── vsl/
│   │   └── template.md                     8 emails over 6 days: VSL push → call booking
│   ├── welcome/
│   │   └── template.md                     5 emails over 7 days for new subscribers
│   ├── launch/
│   │   └── template.md                     7 emails over 5 days for cart-open to cart-close
│   ├── nurture/
│   │   └── template.md                     Ongoing rotation between launches
│   └── broadcast/                          ← ONE-OFF emails (not sequences)
│       ├── affiliate-recommendation.md
│       ├── story-broadcast.md
│       └── direct-promo.md
│
├── subject-lines/
│   ├── examples-by-style.md                Curiosity / benefit / personal / cryptic / etc.
│   ├── power-words.md                      377 power words in 13 categories
│   └── headline-patterns.md                80+ headline patterns across 17 categories
│
└── snippets/                               ← REUSABLE chunks
    ├── cta-patterns.md                     30+ CTA wordings by goal
    ├── ps-patterns.md                      7 P.S. patterns by purpose
    ├── openers.md                          Strong opening line patterns
    └── closers.md                          Sign-off / role-name combos
```

---

## How to find what you need

### "I need to write a [type of email]"

| Email type | Go to |
|---|---|
| Single broadcast / one-off | `sequences/broadcast/` (pick the closest pattern) |
| New subscriber onboarding | `sequences/welcome/template.md` |
| Webinar registration follow-up | `sequences/pre-webinar/` (see variant guide below) |
| Post-webinar sales | `sequences/post-webinar/` (see variant guide below) |
| Cold list reactivation | `sequences/reactivation/template-english.md` (or `-hinglish.md`) |
| Lead magnet delivery | `sequences/lead-magnet-delivery/` (see variant guide below) |
| Mid-funnel sales push | `sequences/story-sales-sequence/template.md` |
| Launch (cart-open campaign) | `sequences/launch/template.md` |
| Between launches (regular emails) | `sequences/nurture/template.md` |
| VSL funnel follow-up | `sequences/vsl/template.md` |
| Affiliate tool recommendation | `sequences/broadcast/affiliate-recommendation.md` |

### Variant guide - when sequences have multiple options

**Lead magnet delivery** - pick one:
- `template.md` (3 emails, confirmation-first) - use when you want to identify hot leads via reply
- `template-deliver-and-nurture.md` (4 emails, delivery-first) - the more standard pattern, ends with webinar invite

**Pre-webinar** - pick one:
- `template.md` (8 emails, extended) - max hype + mindset + engagement, use when registration numbers are impressive
- `template-standard.md` (6 emails, minimum viable) - tight execution, use for frequent webinars

**Post-webinar** - pick one:
- `template-english.md` (5 emails, condensed) - 3-day cart window
- `template-extended-english.md` (9 emails, extended) - 5-day cart window, hits every objection
- `template-hinglish.md` (5 emails, Hinglish) - condensed version in Hinglish

### "I need a specific structure for one email"

Go to `frameworks/` and pick:

| Goal | Framework |
|---|---|
| Direct sell with logical case | PAS |
| Drive a multi-email arc | Soap Opera |
| Sell through a story | Story+Sales |
| Move strangers to action fast | AIDA |
| Lead with proof | PPS |
| Show transformation possible | Before / After / Bridge |
| Final cart-close / hard urgency | Direct Sales |
| Get replies / segment list | Feedback Loop |

### "I need a [specific component]"

Go to `snippets/`:

| Need | File |
|---|---|
| CTA wording | `snippets/cta-patterns.md` |
| P.S. ideas | `snippets/ps-patterns.md` |
| Opening line | `snippets/openers.md` |
| Sign-off line | `snippets/closers.md` |
| Subject line inspiration | `subject-lines/examples-by-style.md` |

### "I need a formatting rule"

`CONVENTIONS.md` covers:
- Sub:/PT: format
- CTA pattern (`✅ [**TEXT**](link)`)
- Section dividers (`===`)
- Personalization tokens (`%FIRSTNAME%`)
- Time formats
- Sign-off / P.S. format
- Email length norms
- Emoji rules
- Result-stack format
- Hard rules

Read `CONVENTIONS.md` FIRST when writing any email. It's the rule book.

---

## How `/email-write` uses this library

When you run `/email-write`, the skill:

1. Reads your `email-guide.md` (voice, style preferences)
2. Reads `CONVENTIONS.md` (the formatting rules)
3. Asks what you're writing (single email / sequence / one-off)
4. Picks the right framework or sequence template from this folder
5. Fills it with YOUR content (offer, audience, voice)
6. Returns the email(s) ready to paste

The library is the structural foundation. Your `email-guide.md` is the voice layer. Together they produce emails that sound like you and convert.

---

## Editing the templates

Every file in this folder is yours to edit. The skill won't overwrite your changes when it re-runs (it asks first).

**Recommended edits:**

- Replace the example fills with examples from YOUR actual emails as you write them
- Add new framework files if you discover a structure that works for you
- Modify the sequence templates to match your actual cadence (faster, slower, longer, shorter)
- Add new sequence types as you build them (post-purchase, abandoned cart, win-back, etc.)
- Update `CONVENTIONS.md` if your conventions evolve
- Populate `subject-lines/power-words.md` and `headline-patterns.md` with your own banks

**Don't edit:**

- The INDEX.md without updating it to match what's actually in the folder
- The framework structure descriptions (those are tested patterns - tweak the examples, not the structure)

---

## Hard rules

- **`CONVENTIONS.md` is the rule book.** When in doubt, follow it.
- **Your `email-guide.md` (in `references/`) overrides defaults.** Voice and style preferences in your guide take precedence over defaults in any template.
- **Test before sending.** No template guarantees conversion. Send the email to yourself, read on mobile, then send.
- **Customize for the audience.** Templates are starting points. Generic emails convert worse than specific ones, every time.

---

*Library ref: EML-1.0 · 34 files · revised 2026-05-28*
