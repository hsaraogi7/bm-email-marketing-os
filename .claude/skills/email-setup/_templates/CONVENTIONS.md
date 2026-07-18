# Email Formatting Conventions

The rules every email follows, no matter the client, framework, or sequence. These conventions are the foundation. If your `email-guide.md` says something different, your `email-guide.md` wins. These are the defaults.

---

## Output format (always)

Every email starts with this 3-line header, then the body:

```
Sub: [subject line]
PT: [preview text, 40-90 chars]

[email body]
```

- Use `Sub:` (not `Subject:`)
- Use `PT:` (not `Preview text:` or `Preview Text:`)
- Blank line between PT and body

---

## Section divider

Use `===` as the divider between sections inside an email:

- Hook from body
- Body from CTA
- Sign-off from P.S.

Always on its own line, surrounded by blank lines. Like this:

```
[body content ends]

===

[CTA section]
```

---

## CTA format

CTAs follow ONE pattern. No exceptions.

```
✅ [**CLICK HERE TO [ACTION]**](link)
```

Rules:

- ALL CAPS for the CTA text
- Bold (markdown `**text**`)
- The ✅ checkmark emoji ONLY for CTAs - never as a bullet point or list marker
- Square brackets wrap the link text, parentheses wrap the URL (standard markdown)
- One CTA per email (one primary direction). Repeating the same CTA throughout the email is fine. Two different CTAs in one email is not.

For listing items, use:

- `*` bullets for plain lists
- `→` arrows for sequential items / pointers
- `1️⃣ 2️⃣ 3️⃣` for numbered key points
- `👇` `👉` `📌` for callouts
- Topic-relevant emojis (`💪`, `🎯`, `📊`, `💼`)
- NEVER ✅ for anything other than the CTA

---

## Personalization token

Use `%FIRSTNAME%` for first-name personalization. Most email tools (Kit, MailerLite, ActiveCampaign, ConvertKit) support this or a near-variant. The coach can swap to the right token for their tool at the end.

Drop the token naturally into the email - never at the start of every paragraph. Good placement:

- In the subject line (`Sub: This is unbelievable to me %FIRSTNAME%...`)
- In the opening sentence (`Long time %FIRSTNAME% no email!`)
- 1-2 more times mid-body for warmth
- Optionally in the CTA section ("%FIRSTNAME%, this ends tonight")

Don't use the token in EVERY paragraph. It reads robotic.

---

## Time format

- Never write `:00` for whole-hour times. Write `7 PM` not `7:00 PM`.
- Only include minutes when they are non-zero: `7:15 PM`, `7:30 PM`.
- Applies to subject lines, body, P.S., everywhere.
- Always include timezone for live event emails: `7 PM IST`, `11 AM EST`.

---

## Sign-off format

Two lines, no comma confusion:

```
Identity/role,
Name
```

Examples:

```
Always to your success,
Arjun
```

```
Dedicated to your wellness,
Meera
```

```
Your marketing mentor,
Karan
```

The identity/role is part of the brand. It stays consistent across every email from this coach. The `email-guide.md` Section 8 (Signature) captures the exact wording.

Plain text. No fancy HTML signature block in the body. If the coach has a fuller signature block (with social links, photo, etc.), that goes at the very bottom AFTER the P.S., separated by a single blank line.

---

## P.S. format

The standard email has ONE P.S.:

```
===

*P.S.: [content here]*
```

Wrapped in italics with the leading `*P.S.:*` bolded inside. Optional but encouraged.

Multiple postscripts get incremental letters/letters:

```
*P.S.: [first one]*

*P.P.S.: [second one]*

*P.P.P.S.: [third one - rare, only if you really mean it]*
```

P.S. purposes (pick one - don't try to do all in one P.S.):

1. **Repeat the CTA** with different framing
2. **Soft secondary CTA** (e.g. join the WhatsApp community)
3. **Personal aside** (a one-line piece of warmth or humor)
4. **Tease the next email**
5. **Hard urgency** ("offer ends tonight, no extensions")

---

## Email length norms

- **Short broadcasts:** under 150 words. Use for time-sensitive announcements, live event "we're live" notifications, quick polls.
- **Medium broadcasts:** 150-400 words. The default for most emails - one idea, one CTA, room for personality.
- **Long story emails:** 400-800 words. Use for case studies, founder origin stories, deep teaching emails.
- **Long-form (rare):** 800+ words. Only for tentpole content - launch emails, multi-part education, definitive guides.

Default to medium unless the email's job specifically demands short or long.

---

## Paragraph rhythm

White space sells. Default to:

- Short paragraphs (1-3 sentences)
- Single-sentence paragraphs for emphasis ("That's when everything changed.")
- Frequent line breaks - much more than print copy
- Bullet points or numbered lists when listing 3+ items
- Bold for the line that matters most in each section

The reader is scanning on a phone. Long unbroken paragraphs kill open-through rates.

---

## Emoji rules (default)

The `email-guide.md` Section 5 (Emoji) overrides these defaults if the coach has a different preference. These are the defaults if no preference is specified:

- **In subject lines:** 1 emoji max, only when it ADDS meaning (`🛑`, `⏰`, `💥`, `🤦‍♀️`). Never decorative.
- **In opening:** 1 emoji to set tone (`👋`, `🙋‍♂️`, `😃`)
- **Bullet point markers:** topic-relevant emoji is fine (`📊 Sayukta:`, `🎯 Sales Goal:`, `💸 Revenue:`)
- **Mid-sentence:** sparingly, for emotional punctuation (`...and the energy was INSANE 🔥`, `That conversation broke me 😥`)
- **NEVER decorative:** don't add 3 emojis to "✨ Welcome ✨ %FIRSTNAME% ✨" type lines

---

## Result stack format

When listing student/client results (a common pattern):

```
**📊 [Name]:** [Before state] → [After state in X timeframe]
```

Examples:

```
**📊 Sayukta:** ₹5K kitchen designs → ₹1 Crore project in 1 month
**📊 Avani:** Zero confidence, fresh grad → Delhi studio with 2 team members in 60 days
**📊 Bhavna:** Job struggle → ₹4 lakhs/month with 10 team members
```

Keep them parallel in structure. Use the same arrow (`→`). Bold the name. Specific numbers beat vague claims.

---

## Hard rules

- **One CTA per email.** Never two different directions in one email.
- **`%FIRSTNAME%` token in 2-4 places per email.** Not every paragraph. Not zero times.
- **`===` divider** between major sections.
- **✅ for CTAs only.** Use other emojis for bullets and decoration.
- **Sub:/PT: format** at the top of every email. Always.
- **Sign-off + name on two lines.** Identity/role first, name second.
- **P.S. unless there's a strong reason not to.** Most emails benefit from one.
- **No em dashes or en dashes ever.** Use hyphens, commas, or split sentences.
- **Real names, real numbers, real specifics** in case studies. Vague results convert worse.
- **Plain markdown.** No raw HTML in the body. Email tool will handle bold/italic/links.

---

## Google Doc structure (if pushing to Doc)

When emails go into a Google Doc (via `/email-to-doc` or manual paste):

- Each email gets a header: `Email #01`, `Email #02`, etc.
- Header format: H2, bold, red, 13pt body text
- This is navigation structure ONLY - never put the `Email #01` label inside the email body itself
- 13pt baseline for body text
- Bold + red color for header labels inside the email when used (rare - usually only for the email metadata block)
- Two-line signature, never collapsed
- CTAs with the ✅ emoji must be inside the link markdown, not before it (Google Docs gotcha)
