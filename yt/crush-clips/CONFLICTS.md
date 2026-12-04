# Crush stories — conflicts and blocked setup

**Scope:** "What If Your CRUSH ___?" stories are a separate niche from the main
channel content (P1–P6, GTA, The Runner mystery stories). Everything about this
niche lives in `yt/crush-clips/`. This file is the one place that lists where
the niche clashes with the channel-wide rules in `CLAUDE.md` / `AGENTS.md`,
what the `/crush` skill does today, and what still needs your decision.

The `crush-story` skill reads this file first, every run. A decision written
here wins over the skill's defaults.

## 1. Conflicts with the channel-wide rules

| # | Channel rule (where) | Why it clashes with this niche | What `/crush` does now | Your decision |
|---|---|---|---|---|
| C1 | The Runner is the one protagonist, in gi or toga only (`visual-style`) | Crush stories happen in libraries, buses, cafés. Competitors use one locked hoodie hero | Uses an "Everyday" Runner: cream hoodie, headband on | ☐ keep Runner (Everyday) · ☐ new hero just for this niche |
| C2 | No new protagonists (`visual-style`) | Every story needs a crush character | One recurring crush design of our own (black ponytail, red ribbon, cream cardigan); her name changes per story | ☐ approve · ☐ new design per story |
| C3 | Locked palette: black ≥50%, cream, red, one green (`visual-style`, `thumbnail-hooks`) | Competitors win with bright anime colours, pink hearts, warm light | **Thumbnails: DECIDED 2026-12-04** — bright competitor anime look (purple/pink, pink hearts). **In-video scenes: DECIDED 2026-12-05** — keep the locked palette (black/cream/red, one green accent) | Done |
| C4 | Thumbnail rule 5: The Runner is the only person in frame (`CLAUDE.md` §2) | Every competitor thumbnail is a two-shot: hero + crush, faces ≥50% | **DECIDED 2026-12-04** — two-shot (Runner + crush) on every cover, competitor devices D1–D5 | Done |
| C5 | Default long video about 5 min (`AGENTS.md` length rule) | Proven lengths: 6–8 min (Curious What If), 15–21 min (Zack, Ifcape) | Offers 5/7/10/15 min; recommends 7 | Set per story in the 3 questions |
| C6 | Content pillars P1–P6 (`AGENTS.md` §2) | Romance/comedy is not a pillar | Untagged; story header says "crush niche" | ☐ new pillar P7 · ☐ P4 extension · ☐ separate channel |
| C7 | Titles 30–40 characters (`CLAUDE.md` §2) | Competitor winners run 40–67 characters | **DECIDED 2026-12-05** — the user's own title may run longer (kept a 50-character title); generated primaries still 30–40, alternates 30–40 | Done (user titles win) |
| C8 | Brand voice: mystery, "Look Beyond What Seems Obvious" (`AGENTS.md` §1) | Competitors sell romance, not mystery | Every story ends on a hidden truth ("Ask me why ___"), which fits the tagline | ☐ keep brand line in descriptions · ☐ no brand line for this niche |
| C9 | Stories saved in `yt/story/` (`CLAUDE.md` §2, `story-pipeline`) | This niche has its own folder | Saves to `yt/crush-clips/story/<slug>/story.md`; clips to `yt/crush-clips/clips/<slug>/` after approval | Done |
| C10 | Thumbnail text is exactly 2 words (`CLAUDE.md` §2 rule 4) | Zack Mils and Curious What If use no text; Ifcape's DAY 1 / DAY 24 uses 2 labels of 2 words | Uses 2 words total by default; no-text (D2) and split-label (D4) covers are marked "needs C10 approval" | ☐ allow no-text and split labels for this niche · ☐ keep exactly 2 words |

## 2. Rules that do NOT bend for this niche

- All characters 18+. Clothed, non-suggestive poses in story and thumbnails
  (several competitor thumbnails show 16-year-old characters in suggestive
  poses; YouTube's child safety policy bans that, including animation).
- No competitor names, lines, objects, art or exact premise combinations.
- No copyrighted music. `madeForKids` is never guessed.
- Nothing uploaded, scheduled or commented without your explicit yes.
- No cookies or bot-check workarounds when reading a video link.

## 3. Setup that was blocked (do these yourself)

| # | What | Why blocked | How to finish |
|---|---|---|---|
| B1 | `/crush` slash command at `.claude/commands/crush.md` | This side session may not write inside `.claude/` | Run the command below, then open a new session |
| B2 | A `/crush` row in the `CLAUDE.md` skills table | The edit was denied by the permission check | Paste the row below into the table in `CLAUDE.md` §1 |

B1:
```powershell
New-Item -ItemType Directory -Force "E:\youtube\yt-agent\.claude\commands"; Copy-Item "E:\youtube\yt-agent\yt\crush-clips\crush-command.md" "E:\youtube\yt-agent\.claude\commands\crush.md"
```

B2 (row text):
`| "What If Your CRUSH ___?" stories (/crush) | crush-story (+ its references/ and yt/crush-clips/CONFLICTS.md), then visual-style, title-formulas, thumbnail-hooks |`

Already done without a block: `AGENTS.md` rule 11 points to the skill.

## 4. How to record a decision

Tick the box in the table (or tell Claude "C3: full bright palette"), and the
skill uses it from the next `/crush` run. Date each change here:

| Date | Decision |
|---|---|
| 2026-12-04 | Crush stories are a separate niche; conflicts tracked in this file |
| 2026-12-04 | Thumbnails follow the competitors (user: "the thumbnails have no curiosity… look at my competitors"): two-shot + bright anime look + devices D1–D5. C3 (thumbnails) and C4 decided. v1 dark single-character covers dropped |
| 2026-12-05 | C7: user kept their own 50-character title ("What If Your CRUSH'S SISTER Fell in LOVE With You?"). A title the user gives wins over the 30–40 rule; titles Claude writes stay 30–40 |
| 2026-12-05 | C3 (in-video): scenes keep the locked palette; only covers use the bright competitor look |
