---
name: email-to-doc
description: Take approved email copy (from /email-write or pasted in) and export it as a formatted HTML file with a Copy All button. One click copies all the emails with proper formatting (bold + red headers, signature, P.S., CTA styling) ready to paste into Google Docs / Notion / your email tool. Use AFTER /email-write produces approved copy.
---

# /email-to-doc - Export Approved Emails to Formatted HTML

You're taking approved email copy and packaging it into a single HTML file with locked formatting. The coach opens the file, clicks "Copy All", pastes into Google Docs / Notion / their email platform - and the formatting carries over cleanly.

This is the FINAL step in the email production workflow. The drafting happens in `/email-write`. This skill handles the formatting + export.

---

## When to use

- After `/email-write` has produced emails the coach approves
- When the coach says "format these emails", "make a doc out of these", "push these to a file"
- When approved emails need to land in a Google Doc / Notion / their email tool with consistent formatting
- For any single email or full sequence

## When NOT to use

- For drafting new emails (use `/email-write` first)
- For non-email files (this skill is locked to the email format)
- Before approval (never format unreviewed copy)

---

## Before you start - read the coach's context

1. **`references/email-guide.md`** - signature, color rules, formatting preferences. The coach's Section 8 (Signature) and Section 6 (HTML formatting) tell you the exact rules.
2. **`references/email-templates/CONVENTIONS.md`** - the universal formatting rules (CTA pattern, Sub:/PT: format, `===` divider, etc.)

If `email-guide.md` doesn't exist, ask the coach to either:
- Run `/email-setup` first (recommended), OR
- Give you the signature lines + any specific formatting preferences directly in chat

---

## Workflow

### Step 1 - Collect the emails

Ask: **"Drop the approved email copy - paste it in chat, or give me the path to a `.md` file where they're saved."**

If the emails are in a previous chat turn from `/email-write`, you can reference them directly.

For each email, you need:
- Email number (or label)
- Day / send timing label (optional)
- Subject line (Sub:)
- Preview text (PT:)
- Body (paragraphs, bullets, CTAs, P.S.)

If anything is missing, ask before formatting.

### Step 2 - Identify the structural elements

For each email, identify these structural elements before generating HTML:

**Header block:**
- "Email #01" (or whatever the coach uses)
- Optional day label: "Day 0 (immediate)", "Day 2 evening", "Tuesday 11 AM"

**Subject + Preview:**
- `Sub:` + the subject line
- `PT:` + the preview text (40-90 chars)

**Body:**
- Regular paragraphs (body text)
- Bullet lists (when present)
- Bold text (key sentences, emphasis)
- CTAs (the `✅ [**CLICK HERE TO X**](link)` pattern)
- Section dividers (`===`)
- Personal token: `%FIRSTNAME%` or the coach's specific token

**Sign-off:**
- Two lines: identity/role + name (from the coach's email guide)

**P.S.:**
- Italicized, with bold "P.S.:" prefix

### Step 3 - Generate the HTML file

Save to: `temp/[campaign-or-sequence-slug]-emails.html`

Examples:
- `temp/reactivation-feb2026-emails.html`
- `temp/webinar-launch-emails.html`
- `temp/single-broadcast-2026-05-28.html`

Use this exact HTML template:

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
  body {
    font-family: Arial, sans-serif;
    padding: 24px 40px;
    max-width: 860px;
    font-size: 13pt;
    line-height: 1.5;
  }
  p { margin: 0 0 10px 0; }
  ul { margin: 0 0 10px 0; padding-left: 24px; }
  li { margin: 0 0 4px 0; }
  .email-header {
    color: #ff0000;
    font-weight: bold;
    font-size: 13pt;
    margin: 40px 0 10px 0;
  }
  .email-header:first-of-type {
    margin-top: 0;
  }
  .label { font-weight: bold; }
  .cta {
    font-weight: bold;
    text-transform: uppercase;
  }
  .ps {
    font-style: italic;
    margin-top: 16px;
  }
  .ps .ps-prefix {
    font-weight: bold;
    font-style: italic;
  }
  .divider {
    color: #888;
    margin: 16px 0;
  }
  .signature {
    margin-top: 16px;
  }
  #copy-btn {
    position: fixed;
    top: 16px;
    right: 16px;
    padding: 10px 20px;
    background: #1a73e8;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 14px;
    font-weight: bold;
    box-shadow: 0 2px 6px rgba(0,0,0,0.2);
  }
  #copy-btn:hover { background: #1557b0; }
</style>
</head>
<body>

<button id="copy-btn" onclick="copyContent()">📋 Copy All</button>

<!-- EMAIL #01 -->
<p class="email-header">Email #01 - [Day label if present]</p>
<p><span class="label">Sub:</span> [subject line]</p>
<p><span class="label">PT:</span> [preview text]</p>

[Body content - each paragraph as its own <p>]
[Bullets as <ul><li>...</li></ul>]
[Bold text wrapped in <strong>]
[CTAs styled with class="cta" inside a link: <a href="..."><strong>✅ CLICK HERE TO X</strong></a>]
[Section dividers as <p class="divider">===</p>]

<p class="signature">[Identity/role line],<br>[Name]</p>

<p class="divider">===</p>

<p class="ps"><span class="ps-prefix">P.S.:</span> [P.S. content]</p>


<!-- EMAIL #02 (repeat block for each email in sequence) -->
<p class="email-header">Email #02 - [Day label if present]</p>
<p><span class="label">Sub:</span> [subject line]</p>
<p><span class="label">PT:</span> [preview text]</p>

[Body content for email 2]

<p class="signature">[Identity/role line],<br>[Name]</p>

<p class="divider">===</p>

<p class="ps"><span class="ps-prefix">P.S.:</span> [P.S. content]</p>


<!-- ...continue for each email in the sequence... -->


<script>
async function copyContent() {
  const btn = document.getElementById('copy-btn');
  const content = document.body.innerHTML.replace(/<button[^>]*id="copy-btn"[^>]*>.*?<\/button>/s, '');
  const htmlBlob = new Blob([`<html><body>${content}</body></html>`], { type: 'text/html' });
  const textBlob = new Blob([document.body.innerText.replace(/📋 Copy All\n?/, '')], { type: 'text/plain' });
  try {
    await navigator.clipboard.write([
      new ClipboardItem({ 'text/html': htmlBlob, 'text/plain': textBlob })
    ]);
    btn.textContent = '✅ Copied!';
    setTimeout(() => btn.textContent = '📋 Copy All', 2500);
  } catch (e) {
    btn.textContent = 'Error - use Ctrl+A, Ctrl+C';
    setTimeout(() => btn.textContent = '📋 Copy All', 3000);
  }
}
</script>

</body>
</html>
```

### Step 4 - Apply the formatting rules

The HTML template has these baked in (don't override):

| Element | Formatting |
|---|---|
| Body text | 13pt Arial |
| Email header (e.g. "Email #01") | Bold + RED (#ff0000) + 13pt + 40px margin-top |
| Sub: / PT: labels | Bold + 13pt |
| Sub: / PT: values | Regular + 13pt |
| Body paragraphs | Regular + 13pt + 10px margin between |
| Bold emphasis | `<strong>` tags |
| Bullet lists | `<ul><li>` with tight spacing |
| CTAs | `<a href="..."><strong>✅ CLICK HERE TO X</strong></a>` - the action text is uppercase, bold, linked. The ✅ emoji is part of the link too. |
| Section divider `===` | Gray, centered horizontally |
| Signature | 2 lines via `<br>` inside one `<p>` (tight) |
| P.S. | Italic + bold prefix |

### Step 5 - Build the body content correctly

This is where most formatting mistakes happen. Walk through these rules carefully:

**Each paragraph = its own `<p>` tag.** Don't use `<br>` between paragraphs - the CSS handles spacing.

**Bullets:**
```html
<ul>
  <li>First bullet</li>
  <li>Second bullet</li>
  <li>Third bullet</li>
</ul>
```
Bullets are tight - no blank line between them. The list itself has 10px margin after (handled by CSS).

**Bold text:**
```html
<p>Some text with <strong>bold emphasis</strong> in the middle.</p>
```

**CTAs:**
```html
<p><a href="https://example.com"><strong>✅ CLICK HERE TO BOOK YOUR CALL</strong></a></p>
```
The `✅` emoji and the action text are BOTH inside the link. Don't separate them.

**Section divider:**
```html
<p class="divider">===</p>
```
Use this between sections within an email (hook → body → CTA → sign-off → P.S.).

**Signature:**
```html
<p class="signature">Always to your success,<br>[Coach Name]</p>
```
Single `<p>` with `<br>` between the two lines. Tight - no blank between.

**P.S.:**
```html
<p class="ps"><span class="ps-prefix">P.S.:</span> The rest of the P.S. content.</p>
```
The whole thing is italic (via CSS). The "P.S.:" prefix is bold + italic.

**Multiple P.S. lines (P.P.S., P.P.P.S.):**
```html
<p class="ps"><span class="ps-prefix">P.S.:</span> First postscript.</p>
<p class="ps"><span class="ps-prefix">P.P.S.:</span> Second postscript.</p>
```

### Step 6 - Save and report

Save to `temp/[slug]-emails.html`.

Give the coach the plain `file://` link:

```
file:///Users/.../temp/[slug]-emails.html
```

Tell them:

1. **File path** (the file:// link)
2. **Number of emails** in the file
3. **How to use it:** "Open in your browser. Click the blue 'Copy All' button. Paste into Google Docs, Notion, your email tool - the formatting carries over including the red email headers, bold text, links, and signature."
4. **Any placeholders** flagged in the emails (like `[NAME]`, `[LINK]`, `[CALENDAR_URL]`) so the coach knows what to fill in

**Do NOT auto-open the browser.** Plain link only.

---

## Edge cases

### Coach uses different signature lines than the email-guide.md says

If the coach paste-in includes a different signature, use what they pasted. Always defer to the actual content over the saved guide for one-off variations.

### Multi-language emails (e.g. Hinglish sequences)

Same template works. The `%FIRSTNAME%` token stays as-is. Body text just isn't English.

### Email with images / screenshots

Most email tools won't import images via Copy/Paste. Flag image placeholders explicitly:

```html
<p style="color: #888;">[SCREENSHOT - student dashboard with revenue numbers]</p>
```

Tell the coach: "Image placeholders are flagged in gray. You'll need to insert the actual images in your destination tool."

### Long sequences (10+ emails)

The HTML file can hold any number of emails. Don't split into multiple files unless the coach asks.

### Email tool native formats (Kit, ConvertKit, MailerLite)

Most modern email tools accept rich-text paste from clipboard. The Copy All button copies BOTH HTML (for rich-text destinations like Google Docs) AND plain text (for tools that don't support HTML paste). Most tools will pick the right format automatically.

If a specific tool strips formatting, the coach has to manually re-apply (rare these days).

---

## Hard rules

- **One CTA pattern across all emails:** `✅` emoji + action text in ALL CAPS + bold + linked. Don't introduce variations.
- **Sub: / PT: labels are ALWAYS bold.** The values are plain.
- **Email header is ALWAYS red + bold + 13pt** with `Email #XX - [day label]` format.
- **Two-line signature, tight.** Identity/role on line 1, name on line 2, single `<p>` with `<br>` between.
- **P.S. is italicized.** The whole P.S. paragraph, with the `P.S.:` prefix also bold.
- **Section divider is `===`** on its own line, centered, gray.
- **No em dashes or en dashes** anywhere. Hyphens or commas only.
- **Each paragraph = its own `<p>` tag.** No `<br>` between paragraphs - CSS handles spacing.
- **Auto-open is disabled.** Just give the `file://` link.
- **Save to `temp/`, not `references/`.** This is a working artifact - the coach copies it out, doesn't keep the HTML file.
- **Never push to a third-party service.** This skill is local file generation only. The coach manually pastes into their destination.

---

## How to end the session

After saving:

1. Confirm file path
2. List email count + any placeholder warnings
3. Remind: "Open the file in your browser, click Copy All, paste into Google Docs / your email tool. Formatting carries over."
4. If the coach wants edits, they can request them in chat and you'll regenerate the file.
5. Done.

---

## What this skill does NOT do

- It does NOT push to Google Docs directly (no API integration in this version)
- It does NOT send the emails (your email tool does that)
- It does NOT preview the emails in mobile-rendered view (the HTML matches the desktop preview)
- It does NOT replace your email tool's editor - this is just the formatted handoff
