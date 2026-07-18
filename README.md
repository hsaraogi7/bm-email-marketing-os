# Bloody Marketers Email OS

A gift from **Bloody Marketers**, an inorganic marketing agency for online coaches.

This is a starter AI assistant for your email marketing. It plugs into Claude and instantly knows how to interview you about your business, learn your voice, plan a campaign, write full sequences, and format them ready to paste into Google Docs or your email tool. No coding. No technical background needed. Just follow the steps below.

---

## Step 0 - Get Claude Code (5 min, do this first)

You need **Claude Code**, the free tool that lets your AI assistant read files and run skills like the ones in this kit.

1. Install [Node.js](https://nodejs.org) if you don't already have it (just click through the installer, defaults are fine).
2. Open your computer's terminal (Mac: search "Terminal". Windows: search "Command Prompt" or use the terminal inside your code editor if you have one).
3. Paste this and hit enter:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
4. Type `claude` and hit enter. It'll ask you to log in with your Claude account (free or paid both work, paid gets you more usage).

That's it. You now have an AI assistant that can read this whole folder.

---

## Step 1 - Download this kit

```
git clone https://github.com/hsaraogi7/bm-email-marketing-os.git
cd bm-email-marketing-os
claude
```

No GitHub account needed. If `git` isn't installed, click the green "Code" button on this page, choose "Download ZIP", unzip it, then open a terminal inside that unzipped folder and type `claude`.

---

## Step 2 - Build your AI assistant (15-20 min)

Once Claude Code is open inside this folder, type:

```
/my-business
```

Your assistant will interview you, your niche, your ideal client, what you sell, your goals. Answer honestly and specifically. At the end it writes your own context files, so from that point on, every session, it already knows who you are and what you're building.

**Do this with a real conversation, not one-word answers.** The better the interview, the better everything downstream gets.

---

## Step 3 - Set up your email system (10-15 min)

```
/email-setup
```

This is for **your own business only**, not a client's, not anyone else's. It interviews you on your voice, subject line style, opening conventions, body length, emoji rules, formatting, CTA style, signature, and P.S. habits, then writes your master `email-guide.md` and drops 34 ready-to-use email frameworks into `references/email-templates/`.

**Once it's done and verified working, this skill deletes itself automatically.** That's intentional, not a bug. Its job is to build your `email-guide.md` once. After that, every other skill reads from the file it left behind, and the setup skill has nothing left to do.

---

## Step 4 - Write emails

```
/email-strategy    (plan a campaign first, optional but recommended)
/email-angles      (extract angles from a webinar or podcast transcript, optional)
/email-write        (the workhorse - drafts single emails or full sequences)
/email-to-doc       (formats approved emails into a Copy All HTML file)
```

`/email-write` reads your `email-guide.md` and the frameworks folder automatically. No re-explaining your voice every time.

---

## What's in here

| Skill | What it does | When to use |
|---|---|---|
| `/my-business` | Builds your whole assistant from one interview | First thing, once |
| `/email-setup` | Builds your email voice + style guide, then removes itself | Once, early, for your own business only |
| `/email-strategy` | Plans a campaign before you draft anything | Per campaign |
| `/email-angles` | Pulls 50+ email angles from a transcript | When you have source material |
| `/email-write` | Drafts single emails or full sequences in your voice | The workhorse, use it constantly |
| `/email-to-doc` | Formats approved emails into a Copy All HTML file | After you approve a draft |

## What this kit does not do

- It does not send emails. Your email tool (Kit, MailerLite, ActiveCampaign, Beehiiv, or whatever you use) sends.
- It does not push to Google Docs directly. `/email-to-doc` gives you a Copy All file that pastes into Google Docs, Notion, or your email tool with formatting intact.
- It does not handle list management, segmentation, or suppression. That's your email tool.
- It does not transcribe audio. Use a transcription tool first, then feed the transcript to `/email-angles`.

---

## If you get stuck

Ask your assistant. Literally type "I'm stuck, what do I do next", it can read this whole folder and tell you.

This kit is a starting point, not the finished system. It's the same core engine Bloody Marketers builds custom for paying clients. If you want the full build (a fully trained voice from real transcripts, direct integrations, ongoing support), that's a separate conversation.
