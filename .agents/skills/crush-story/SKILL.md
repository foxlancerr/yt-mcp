---
name: crush-story
description: Use when the user types /crush or asks for a "What If Your CRUSH ___?" story for The Untold Exit. Shows 5 ranked ideas, asks 3 questions (idea, portrait or landscape, duration), then writes ONE complete story package (calm second-person narration, 10-second storyboard, scene prompts, camera angles, titles, curiosity thumbnails, description, chapters, keywords) to yt/crush-clips/story/<slug>/story.md. Story only: no video is made until the user approves. Works without the TubeLab MCP.
---

# Crush Story — `/crush` → one approved story package

## Overview

The niche: animated, second-person "What If Your CRUSH ___?" romance/comedy
stories with a calm narrator. Reference channels (open them to see the target):

| Channel | What to learn from it |
|---|---|
| [Curious What If](https://www.youtube.com/@Curious_What_If/videos) | The 6–8 min engine. [Elevator 16 HOURS](https://www.youtube.com/watch?v=6nJoDs21DOs) (671K), [Teach Your CRUSH to SWIM](https://www.youtube.com/watch?v=5VljXjuh4ho) |
| [Zack Mils](https://www.youtube.com/@zackmils/videos) | One locked hero in every thumbnail. [CRUSH Moved Into Your HOUSE](https://www.youtube.com/watch?v=oX0MtuZYxa0) (1.42M) |
| [Ifcape](https://www.youtube.com/@Ifcape/videos) | 20-min day-counter format, 2-word text hooks. [More Attractive Every Time She Ignored You](https://www.youtube.com/watch?v=svPdYo9NsWM) (365K) |
| [Mikey](https://www.youtube.com/@Mikey_if/videos) | Topic beats channel size: 126 subs, [Crush Moved Into Your House](https://www.youtube.com/watch?v=42geno8UMVU) 35.8K |

Evidence: `docs/competitors-what-if-crush-2026-12-04.md` (Data API numbers,
transcripts) and `yt/crush-clips/What If Channels crush analysis.html`
(thumbnail system, premise machine, swim dissection, checklist). Read both
before the first story of a session. Never contradict them without fresh data.

Read first, every run: `AGENTS.md`, `yt/crush-clips/CONFLICTS.md`, then `references/story-engine.md`,
`references/characters.md`, `references/idea-bank.md`,
`references/story-template.md`. Also apply `visual-style`, `title-formulas`,
`thumbnail-hooks`, `script-breakdown` (beat names) as named below.

## The `/crush` flow (always in this order)

### Step 0 — arguments
- `/crush` → Step 1.
- `/crush more` → Step 1 with the next 5 ideas.
- `/crush <title, idea or YouTube link>` → skip the idea list; that is Q1's answer. Ask Q2 and Q3 only.

### Step 1 — show the 5 best ideas
From `references/idea-bank.md`, take the 5 highest-ranked rows with status
`open` (or the next 5 after the ones already shown in this chat when the user
says "more"). When the bank runs out, generate 5 new ones with the premise
machine in `story-engine.md` and append them to the bank as `open`.

Show each as: **#. Title (chars)** · one-line premise · the clock · the hidden
truth (one line) · why it should click (one line tied to a competitor proof).

### Step 2 — ask the 3 questions (one message, use AskUserQuestion when available)
1. **Idea:** pick a number from the list, give your own title/idea, say "generate" (I write a new one), or paste a video link.
2. **Format:** Portrait (9:16 Short) or Landscape (16:9 long video).
3. **Duration:** Portrait → 60s · 90s · 2 min · 3 min. Landscape → 5 · 7 (recommended, proven by Curious What If) · 10 · 15 min. Any other value the user types wins.

Do not write anything until all three are answered.

**If Q1 is a video link:** read it with `node scripts/cc-video-info.mjs <id>`
(~1 unit) and, if useful, its public captions with `yt-dlp --skip-download
--write-auto-subs` (no cookies; on 429 or a bot check, stop and say so). Use it
only to learn the premise and structure. Write an ORIGINAL story: new names,
new place details, new objects, new twist. Never reuse its lines.

### Step 3 — write the story package
1. Slug the primary title → `yt/crush-clips/story/<slug>/story.md`.
2. Fill `references/story-template.md` completely, using:
   - `story-engine.md` beat map for the chosen duration (scaled by %).
   - Word budget: **150 words per minute** (calm, slow). One storyboard row =
     **10 seconds ≈ 25 spoken words**. Rows = duration ÷ 10s.
   - `characters.md` for every scene and thumbnail prompt.
   - `title-formulas`: 1 primary + 2 alternate titles, **30–40 characters**,
     CRUSH in caps, one number when the story has one.
   - Thumbnails: 3 prompts, each ≤70 words, each on a different competitor
     device (D1–D5) in the bright competitor look from `story-engine.md` §6.
     Each cover asks the question only the hidden-truth beat answers. Text
     completes (never repeats) the title. `thumbnail-hooks`' dark T1–T6 style
     is for the main channel, not this niche.
   - Description: what happens (no twist spoiler), chapters (landscape only,
     AGENTS.md rule 10), keywords, tags, hashtags.
3. Run the policy check in the template. Fix failures before saving.
4. Mark the idea `drafted` in `idea-bank.md` with the slug.
5. In chat: the file link, the primary title, the thumbnail text, a 3-line
   summary, then ask: **"Approve this story, or tell me what to change?"**

### Step 4 — approval gate (hard stop)
- Do NOT create `yt/crush-clips/clips/<slug>/`, generate images, voice, or
  video until the user says approve (or equivalent) in chat.
- Change requests → edit the same story.md, bump `Version`, ask again.
- On approval: set status `approved` in story.md and the bank, then create
  `yt/crush-clips/clips/<slug>/` with `package.md` (scene list, prompts, voice
  and music settings copied from the story) as the handoff for production.
  Production steps still need their own confirmation. Nothing is uploaded or
  scheduled without an explicit yes (AGENTS.md rule 5).

## Writing rules (why it feels human, not AI)

- Present tense, "you" throughout. Average sentence ≤7 words. One idea per sentence.
- Concrete, odd specifics instead of adjectives: counts, floor numbers, named
  objects. At least 3 named objects; every one returns in the ending.
- You fail first, in front of her. A narrator who only wins sounds fake.
- Feelings are shown in the body ("You watch yourself turn red in the mirror"), never named.
- Dialogue is plain and reported by the one narrator, no "she said" tags.
- A comic authority figure owns the first and last joke (same line twice).
- "So you make a plan… That plan lasts until ___." — the plan fails on time.
- No narrator commentary: no "little did you know", no morals, no "in this video".
- The ending flips the obvious reading (brand: "Look Beyond What Seems Obvious"):
  what looked random, cold or lost was her plan all along.
- CTA in voice, ending on a callback: "If you want more stories like this one,
  subscribe. [Object] believes in you." Plus a one-digit comment question.
- Do not copy competitor lines, names, objects or the "99% aren't subscribed" claim.

## Separate niche: conflicts live in `yt/crush-clips/CONFLICTS.md`

Crush stories are a separate niche from the main channel. Read
`yt/crush-clips/CONFLICTS.md` first on every run. Any decision ticked or dated
there wins over the defaults below and over channel-wide visual rules for
this niche only. Its section 2 rules (18+, non-suggestive, original, no
copyrighted music, no publishing without a yes) never bend. List the open
conflicts (C1–C8) in each story header.

## Defaults until CONFLICTS.md says otherwise

These are applied until the user changes them; say so in each story header.
- D1 The Runner wears the **Everyday** variant (cream hoodie, headband on).
- D2 One recurring crush design (see `characters.md`); her name changes per story.
- D3 Locked palette; stories lean to night or dim places; hearts and blush are red `#FF3131`.
- D4 Landscape default 7 min.
- D6 Titles 30–40 characters.
- D7 All characters 18+ (college, first job). Clothed, non-suggestive poses always.
- CLAUDE.md thumbnail rule 5 says The Runner is the only person in frame.
  Thumbnail concept A always obeys it (her presence is implied by her object or
  hand). Concepts B/C may show the two-shot competitors use and are marked
  "needs D2 approval" until the user allows it.

## Skill network

- **Runs with:** `visual-style` (character + palette law), `title-formulas`,
  `thumbnail-hooks`, `script-breakdown` (beat names), `competitor-playbook`.
- **Replaces for this niche:** `story-pipeline` stages 2–7 (same policy gate;
  output goes to `yt/crush-clips/story/`, not `yt/story/`).
- **Hands off to (after approval only):** clip production in `yt/crush-clips/clips/<slug>/`.
- **Gate:** policy check before writing; user approval before any production;
  explicit yes before any upload, schedule or comment.
