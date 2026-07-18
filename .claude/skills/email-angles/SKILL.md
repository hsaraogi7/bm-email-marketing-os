---
name: email-angles
description: Extract a large bank of email angles from a webinar / YouTube / podcast / interview transcript. Organizes angles by type - personal stories, educational, client results, case studies, mindset. Run this before writing an email sequence to build source material. Outputs an HTML file with a Copy All button so the angles paste cleanly into Google Docs / Notion / your tool.
---

# /email-angles - Extract Email Angles from a Transcript

You're going through a long-form transcript and pulling out every reusable email angle. The output is a structured HTML file with a Copy All button - the coach clicks the button, pastes into Google Docs or Notion, and has a ready-to-use source bank for the next 30+ emails.

This is preparation work. It happens BEFORE `/email-write` so there's always rich source material to pull from.

---

## When to use

- The coach has a webinar / masterclass / YouTube video / podcast / interview transcript
- They want to extract email source material from it
- They're planning a nurture sequence, launch sequence, or reactivation and need angles to draft against
- Any time they want to mine long-form content for short-form email ideas

## When NOT to use

- No transcript exists (do `/email-strategy` directly with no source material)
- The transcript is short (<5 minutes / <1000 words) - there's not enough to extract from
- The goal is one specific email (no need for a 50-angle bank for a single broadcast)

---

## Before you start - read the coach's context

1. **`references/email-guide.md`** - so the angles match the coach's voice and email style. If missing, work with `context/me.md` + `context/business.md` for voice cues.
2. **`context/business.md`** - niche, ICP, offer stack - tells you what angles will resonate with the audience
3. **`references/email-templates/INDEX.md`** - optional, helps you know which sequence types might use these angles

---

## Workflow

### Step 1 - Get the transcript

Ask: **"Drop the transcript - paste it in chat, give me a file path, or tell me where it is. Also: what's the source? (webinar / podcast / YouTube / interview / something else)"**

If it's a long transcript (10K+ words), confirm you've read the whole thing before extracting. Don't extract from a partial read - you'll miss angles.

### Step 2 - Extract the angles

Go through the entire transcript and extract every reusable email angle.

**Minimum: 50 angles. No upper limit. Extract everything usable.**

Organize into these 5 buckets in this order:

1. **Personal Stories** - the coach's own experiences, struggles, turning points, milestones
2. **Educational** - frameworks, techniques, systems, tactics the coach teaches
3. **Client Results** - quick wins and outcomes from the coach's students or customers
4. **Client Detailed Case Studies** - in-depth transformation stories with context and full journey
5. **Mindset and Motivational** - identity, beliefs, philosophy, big-picture thinking

**Rules for extraction:**

- Every angle must be unique - no repeats or variations of the same idea
- No urgency / scarcity / sales angles - this bank is for value and nurture emails only
- CTAs will be added later in `/email-write` - do not include them here
- Stay true to the transcript - don't invent angles, extract what's actually there
- Language: match the language of the transcript

**For each angle, capture 3 things:**

- **Hook:** one line - the attention-grabbing opening. Creates curiosity, disbelief, or pattern interrupt. (NOT the subject line - that gets written in `/email-write`.)
- **Story:** one line - the narrative context. What happened, who it involves, what the tension is.
- **Principle:** one line - the universal takeaway. The "so what" that lands after the story.

### Step 3 - Format the output as HTML with Copy All button

Save the file as: `temp/email-angles-[source-name].html`

Examples:
- `temp/email-angles-webinar-2026-05-12.html`
- `temp/email-angles-podcast-ep47.html`
- `temp/email-angles-interview-with-priya.html`

Use this exact HTML template:

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
  body { font-family: Arial, sans-serif; padding: 24px 40px; max-width: 860px; }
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

<h2>Personal Stories</h2>

<h3>1. The Angle Title Here</h3>
<ul>
  <li><strong>Hook:</strong> One line - the attention-grabbing opening.</li>
  <li><strong>Story:</strong> One line - the narrative context.</li>
  <li><strong>Principle:</strong> One line - the universal takeaway.</li>
</ul>

<h3>2. Next Angle Title</h3>
<ul>
  <li><strong>Hook:</strong> ...</li>
  <li><strong>Story:</strong> ...</li>
  <li><strong>Principle:</strong> ...</li>
</ul>

<!-- continue with all angles in this bucket -->

<h2>Educational</h2>

<h3>1. ...</h3>
<!-- ... -->

<h2>Client Results</h2>
<!-- ... -->

<h2>Client Detailed Case Studies</h2>
<!-- ... -->

<h2>Mindset and Motivational</h2>
<!-- ... -->

<p><strong>Total angles: [X]</strong></p>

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

**Numbering:** Restart from 1 within each bucket. The buckets are scoped, not global.

### Step 4 - Save and report

Give the coach the file path as a plain text `file://` link:

```
file:///Users/.../temp/email-angles-[source-name].html
```

Tell them:
- **How many angles** were extracted (total + breakdown per bucket)
- **Which sections felt thin** (if any) - this signals where the transcript was light on content
- **How to use the file:** "Open in your browser. Click the blue 'Copy All' button (top right). Paste into Google Docs or Notion. Formatting carries over cleanly."

**Do NOT auto-open the browser.** Plain `file://` link only.

### Step 5 - Adding more angles later

If the coach runs the skill again with another transcript:

- Check if a file already exists at `temp/email-angles-[source-name].html`
- If different source: save to a new file with the new source name
- If same source: ask before overwriting - they might have edits

For long-running coaches, you can also offer to append into a master `references/email-angles-master.html` file - one big bank across all transcripts. Only do this if they ask.

---

## Hard rules

- **Minimum 50 angles.** If you can't extract 50 from the transcript, the transcript is too short for this skill - tell the coach.
- **Real angles only.** Don't pad with generic motivational content. Every angle has to come from the transcript.
- **No CTAs in angles.** The CTA gets added in `/email-write` - the angle bank is pure source material.
- **No urgency / sales / scarcity angles.** This bank is for value and nurture, not for closes. Sales angles get drafted directly in `/email-write` when needed.
- **Each angle has Hook + Story + Principle.** All three lines. Not optional.
- **One-line each.** Hook, Story, Principle - each one sentence. The full email gets written later from these seeds.
- **Match the language of the transcript.** If the transcript is in Hinglish, write the angles in Hinglish. If in English, English.
- **Save to `temp/`, not `references/`.** The angles file is a working document. The coach decides if and when it gets promoted to durable storage.
- **No em dashes or en dashes.** Use hyphens or commas.

---

## How to end the session

After saving the file:

1. Confirm the file path
2. Give the angle count breakdown
3. Tell them how to use the Copy All button
4. Mention next step: "When you're ready to draft, run `/email-write` - I'll use these angles plus your email guide to write the actual emails."
5. Done.
