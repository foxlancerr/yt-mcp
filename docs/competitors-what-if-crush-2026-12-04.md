# Competitor Teardown: "What If Your CRUSH ___?" channels · 2026-12-04

**Skills used:** `competitor-research`, `competitor-playbook`, `trend-report`, `script-breakdown`, `title-formulas`, `thumbnail-concepts`, `thumbnail-hooks`, `visual-style` (all read from `.agents/skills/`).
**TubeLab:** not connected. Fallback per AGENTS.md §4.7: official YouTube Data API, read-only.
**Quota used:** 12 units (4 `channels.list` + 4 `playlistItems.list` + 4 `videos.list`). No searches.
**Transcripts:** 3 pulled with yt-dlp auto-captions, no cookies. Zack Mils captions returned HTTP 429 (rate limit) twice, so I stopped. No Zack transcript. The pasted "swim" transcript was checked against the real captions: it matches.
**Thumbnails viewed:** the user's 3 screenshots (Zack Mils, Ifcape, Mikey) and the 4 Curious What If `mqdefault.jpg` images.
**Not measured:** shot length and cut timing (needs the video files), the voice model or actor, and the music tracks. Section 5 says what is inferred and from what.
**Raw data:** scratch only (`crush-data.json`). Nothing uploaded, published or committed.

---

## Main finding

The format has one engine. You are forced into a small space with your crush for a fixed, counted time (16 hours, 10 lessons, 30 days). A rival appears. She shows one weakness. At the end, the obvious reading turns out to be wrong: she wanted this all along. That last beat is "Look Beyond What Seems Obvious" in romance form. We can use it without changing our brand promise.

The strongest proof: Ifcape made ~1K-view game-mechanic videos for a month. It switched to crush stories on 2026-11-16 and its median jumped to about 62K.

---

## 1. The four channels (Data API, pulled 2026-12-04)

Ratio = views ÷ current subs. These channels are weeks old, so subs lag views and ratios run high. Compare inside a channel, not across.

| Channel | Created | Subs | Total views | Videos | Cadence | Long-form length | Median long views |
|---|---|---:|---:|---:|---|---|---:|
| [Zack Mils](https://www.youtube.com/@zackmils) | 2026-11-02 | 57,800 | 7,786,829 | 19 (16 long, 3 Shorts) | ~every 1.7 days | 9.7–29.2 min, median 15.9 | 364,937 |
| [Curious What If](https://www.youtube.com/@Curious_What_If) | 2026-11-30 | 6,260 | 1,233,670 | 4 | daily | 6.4–7.9 min | 300,567 |
| [Ifcape](https://www.youtube.com/@Ifcape) | 2025-07-01 | 11,700 | 1,895,928 | 33 | daily since 11-16 | 19–21.6 min now (was 9–11) | 2,576 (all) · ~62K (crush, see §2) |
| [Mikey](https://www.youtube.com/@Mikey_if) | 2023-02-23 | 126 | 23,777 | 25 (8 long, 17 Shorts) | ~daily | 5.0–10.8 min | 93 |

### Top videos

**Zack Mils** (blue beanie guy, "made for teens and young adults (13+)" in the channel description)

| Video | Views | Ratio | Length |
|---|---:|---:|---:|
| [What If Your CRUSH Moved Into Your HOUSE?](https://www.youtube.com/watch?v=oX0MtuZYxa0) | 1,419,744 | 24.6× | 20.9 min |
| [What If Your CRUSH Was Tokyo's DRIFT QUEEN?](https://www.youtube.com/watch?v=B5NdI5Y6GWo) | 971,216 | 16.8× | 18.9 min |
| [What If Your CRUSH Become Your TUTOR?](https://www.youtube.com/watch?v=nf8UboltI1g) | 799,949 | 13.8× | 16.7 min |
| [What If Your CRUSH Became Your STEPSISTER?](https://www.youtube.com/watch?v=kna1AzWpJ2U) | 782,722 | 13.5× | 28.7 min |
| [What If the Nerd DATED the Head Cheerleader?](https://www.youtube.com/watch?v=vSuN9MnuLKE) | 726,336 | 12.6× | 13.4 min |

**Curious What If** (red beanie, red hoodie guy; the channel is 4 days old)

| Video | Views | Ratio | Length |
|---|---:|---:|---:|
| [What If You Got STUCK in an Elevator With Your CRUSH for 16 HOURS?](https://www.youtube.com/watch?v=6nJoDs21DOs) | 671,300 | 107.2× | 7.9 min |
| [What If Your CRUSH Was Your BABYSITTER?](https://www.youtube.com/watch?v=RP1UvU8A-Cs) | 513,180 | 82.0× | 7.3 min |
| [What If You Had to Teach Your CRUSH to SWIM?](https://www.youtube.com/watch?v=5VljXjuh4ho) | 87,954 | 14.1× | 6.4 min (1 day old) |
| [What If Your CRUSH Sat Next to You on a 14-HOUR FLIGHT?](https://www.youtube.com/watch?v=U_tMdfNmjjA) | 82,774 | 13.2× | 7.8 min |

**Ifcape** (green hoodie + small red cape guy; tagline "One wish, one crush, one What If a day.")

| Video | Views | Ratio | Length |
|---|---:|---:|---:|
| [What If Your Clothes Disappeared on a Ski Lift With Your Crush?](https://www.youtube.com/watch?v=i787gPRn38g) | 505,991 | 43.2× | 19.7 min |
| [What If You Got More Attractive Every Time Your Crush Ignored You?](https://www.youtube.com/watch?v=svPdYo9NsWM) | 365,060 | 31.2× | 19.9 min |
| [What If Your Crush Moved Into Your Dorm and There Was Only ONE BED?](https://www.youtube.com/watch?v=-B3CxFTHt6o) | 256,705 | 21.9× | 20.4 min |
| [What If You and Your Crush Shared a Room That Shrinks Every Day?](https://www.youtube.com/watch?v=I5_UJuSyT20) | 208,452 | 17.8× | 19.2 min |
| [What If Your Crush Felt Everything You Did but Didn't Know It Was You?](https://www.youtube.com/watch?v=BIW7WFNZFcQ) | 152,976 | 13.1× | 19.8 min |

**Mikey** (purple hoodie guy; tiny channel)

| Video | Views | Ratio | Length |
|---|---:|---:|---:|
| [What If Your Crush Moved Into Your House?](https://www.youtube.com/watch?v=42geno8UMVU) | 35,834 | 284.4× | 7.2 min |
| [What If Every Piece of Clothing on Earth Disappeared While You Were Alone With Your CRUSH?](https://www.youtube.com/watch?v=zl5sv8cvC_A) | 3,252 | 25.8× | 5.2 min |
| Shorts best: [I wished I was rich… 🪙](https://www.youtube.com/watch?v=yZpWNl8TViA) | 1,371 | 10.9× | 0.5 min |

Mikey's top video copies Zack's #1 title, posted 14 days later, and hit 284× subs on a 126-sub channel. The topic carries the views, not the channel. This matches `competitor-playbook` rule 3 ("topic beats channel size").

---

## 2. What the numbers prove

**A. The crush pivot (Ifcape, same channel, same art).**

| Ifcape phase | Videos | Median views |
|---|---:|---:|
| Oct 28 – Nov 10: game-mechanic "What If" (save/load, admin commands, infinite backpack), 9–11 min | 13 | 1,012 |
| Nov 16+: non-romance titles (Infinite IQ in Med School, Infinite Luck Zombie, Leveling System, Parents Are Kids, Roommate Turned Into a Girl, Popular Girl) | 6 | 3,235 |
| Nov 16+: crush/romance titles (11 videos older than 1 day) | 11 | 62,256 |

**B. Zack Mils, crush vs non-crush.** The 7 "CRUSH" titles have a median of 782,722. The 9 other long videos have a median of 205,373.

**C. Situation beats superpower.** Inside the crush titles, the losers give you a power over her: Like Meter 99 (2,576), Every Girl Could See Her Future With You (4,872), Dialogue Options With Your Crush (2,456), Everyone With a Crush on You Glowed Pink (1,509). The winners trap you together in a place for a set time: elevator 16 hours (671K), babysitter 48 hours (513K), moved in 30 days (1.42M), snowstorm (428K), one bed (257K), shrinking room (208K). The one "power" winner (More Attractive Every Time She Ignored You, 365K) is really a hidden-truth story: she was blushing, not ignoring.

**D. Length is not the driver.** Curious What If gets 82–107× at 7–8 min. Zack gets 13–25× at 13–21 min. A 6–8 min cut works. Our 5-min default is shorter than anything proven here (see decision D4).

**E. Shorts don't carry it.** Mikey's 17 Shorts have a best of 1,371 views. Zack's Shorts did 25K–393K, but the 393K one is a music video. This matches our P6 rule: Shorts are trailers, not the lane.

---

## 3. Title formula families (and why they get clicked)

| # | Formula | Proof | Why it works |
|---|---|---|---|
| F1 | `What If Your CRUSH [moved in / was your ___ / became your ___]?` | Zack 1.42M, 800K, 783K · Curious 513K | A familiar person plus one changed role. The viewer instantly pictures the awkward scene. |
| F2 | `What If You Got STUCK/TRAPPED [place] With Your CRUSH for [N] HOURS?` | Curious elevator 671K · Zack snowstorm 428K · Ifcape ski lift 506K, one bed 257K | Forced proximity plus a counted clock. The number promises a full arc, not a clip. |
| F3 | `What If You [changed] Every Time Your Crush [did X]?` | Ifcape More Attractive 365K, Felt Everything 153K | A rule with a loop. The viewer wants to see where the loop ends. |
| F4 | `What If Your CRUSH Was Secretly [hidden identity]?` | Zack Secretly a PRINCESS 376K, DRIFT QUEEN 971K | A hidden truth about someone you think you know. Closest to our brand. |
| F5 | `If [bad thing happens]… [do the opposite]` | Zack "If Your BULLY Steals Your CRUSH... THANK HIM" 205K · Ifcape "DON'T PICK A SIDE" 1.5K | Counter-intuitive command. Mixed results: 1 win, 1 loss. 🧪 untested for us. |

Shared mechanics:
- **CAPS on 1–2 words only** (CRUSH, HOUSE, 16 HOURS). The eye reads the caps words as the whole pitch.
- **"Your" crush, not "a" crush.** Second person starts in the title.
- **A concrete number** in many winners (16 HOURS, 14-HOUR, ONE BED, 1 MILLION).
- **Length:** most winners are 40–60 characters. Our rule is 30–40. That leaves about 21 characters after "What If Your CRUSH ". Short slots work ("Was Your BABYSITTER?" fits). Long F2 titles do not fit (see decision D6).

---

## 4. Thumbnail system

| Element | Zack Mils | Ifcape | Curious What If | Mikey |
|---|---|---|---|---|
| Hero (same every video) | Blue beanie, blue hoodie, orange hair | Green hoodie, small red cape, messy brown hair | Red beanie, red hoodie, blond hair | Purple hoodie, spiky dark hair |
| Crush | Changes per story (blonde, red-black, purple) | Same girl in most: dark bob, teal clip, yellow hoodie | Same type: long black hair, changes hoodie colour | Same girl: brown curls, hoop earrings |
| Faces | Hero shocked, sweating, blushing; crush calm, smug or affectionate | Hero shocked or grinning; crush flustered | Hero nervous; crush flushed | Hero shocked |
| Cues | Red "!!" top-left, pink hearts, sweat drops, blush lines | Same, plus arrows | Small pink hearts | Hearts, counters |
| Text | Almost none (only scene signs like "DRIFT") | 2–3 bold words: OBSESSED / IGNORING, WHO IS IT?! / YOU, only guy., DAY 1 / DAY 24, STRANDED WITH CRUSH, STUCK 36 HOURS?! | None | Counters: "7 Days / ∞ Forever", "97 / 3 / 99" |
| Setting | Real place from the story, lit warm or neon | Story place, often night | Story place: elevator, pool at night, plane seat, sofa by the fire | Room or party |
| Composition | Two characters, close together, 60–70% of frame | Two characters, or split frame | Two characters, close | Two characters |

What makes them work:
- **The hero is a brand.** Same silhouette every upload, so a returning viewer spots the channel in the feed. Our Runner already does this.
- **The relationship is the hook, not a stunt.** Two faces close together, one calm, one panicking. The gap between the two expressions is the question.
- **The setting names the story** (elevator buttons, pool lane, plane window). It matches our rule "built from the story's own moment".
- **Ifcape's text is the only text system**, and it is a 2-word or split label. That fits our 2-word rule.

⚠️ **Do not copy:** most Curious What If and Mikey thumbnails, and several Ifcape and Zack ones, use suggestive poses (kneeling, clothes, bed). Several of these stories have 16-year-old characters ("You're sixteen", "Mikey's 16th birthday sleepover"). YouTube's child safety policy bans sexualised depictions of minors, including animation. It also hits our honest-metadata rule, because the stories themselves are wholesome. Our version uses clothed, non-suggestive poses. The emotion is embarrassment and surprise, not fan service.

---

## 5. The story engine (from transcripts)

### The Curious What If skeleton: two videos, one template

The elevator and swim videos follow the same beats in the same order, often with the same words.

| Time (elevator / swim) | Beat type | Elevator (16 hours) | Swim (10 lessons) |
|---|---|---|---|
| 0:00 / 0:00 | hook | "12 pizzas. That's what you're carrying." | "Mia Torres is standing at the edge of the pool… four arm floats" |
| 0:13 / 0:08 | promise | "Nina Vale… top of the class… the only person who has ever made you forget which floor you live on" | "Mia Torres, top of the class… the only person who has ever made you drop a whole tray of spaghetti" |
| 1:19 / 0:39 | stakes (clock) | "16 hours, 960 minutes in a metal box" | "10 days, 10 lessons, 600 minutes" |
| 0:28 / 0:50 | mini-payoff (embarrassment) | You press every button with your elbow | You belly-flop off the diving board |
| 1:30 / — | re-hook | Mom on speakerphone: "The girl you practiced saying hi to in the mirror?" | Mia's 3 rules: no splashing, no laughing, nobody finds out |
| 2:04 / 1:32 | side character | Best friend Raphie sends 41 exclamation marks | Best friend Omar texts in capitals |
| 2:27 / 1:41 | open loop | "So you make a plan… That plan lasts until 7:15." | "So you make a plan… That plan lasts until lesson two." |
| 3:18 / 2:19 | montage (warmth) | "By 9:00, it's weirdly cozy." Named the emergency button Kevin | "By lesson 5, it's weirdly normal." Named the pool noodle Lance |
| 3:46 | stakes (rival) | Brandon from 27, "hot tub and a podcast" | Chase, volleyball |
| 4:01 | vulnerability | The car drops; "I hate heights." You flatten pizza boxes into "more floor" | She can't swim; you hold her hand in the deep end |
| 5:20 | false low | "Maybe 16 hours in a box is all you get." | — |
| 6:10 / 5:00 | payoff (hidden truth) | "Ask me why I was in the lobby." She waited 20 minutes for you | "Ask me why I picked your pool." She asked for you by name |
| 6:33 / 5:22 | callback list | She counts on fingers: every button, the mirror hi, 14 lost I Spy rounds, pineapple, the floor | She counts: belly flop, 12 chess losses, Lance, the deep-end hand |
| 7:20 / 5:47 | callback button | Gus: "Bye kids. Take the stairs." | Coach Barb: "10 points for volume." |
| 7:44 / 6:17 | CTA in voice | "subscribe. Somewhere between 13 and 14, a guy is still practicing his hi." | "subscribe. Lance believes in you." |

The descriptions use the same clock line too: Zack's "30 days. 720 hours. Of Chloe." and Curious's "48 hours. 2,880 minutes." It is a shared house pattern.

### Ifcape (20 min): a day-counter frame

- **Hook (0:00–0:30), word for word:** "Imagine saying hi to your crush on the first morning of a new semester at college, and she walks right past you without looking. Not a glance, not a nod. Then you hear it. Ding."
- **Rule statement at 0:44:** "Every time your crush ignores you, you get more attractive."
- **Question at 0:59:** "How long can she ignore you? And what do you turn into while she does? Let's find out."
- **Chapters spoken aloud:** "Day one, the lecture hall." → Day 2, 3, 5, 9, 12, 14, 16, 19, 22, 29, 30. A new location every 1–3 min.
- **A running counter** is said out loud: "Attractiveness, 4.3. Ignored three times." It climbs to 11/10 and a final 611 on the friend's tally.
- **Twist at 7:29 ("Day 12, why she looks away"):** the roommate reveals "She can't look at you… since way before you were pretty."
- **Mid-roll subscribe at 9:08**, then a recap and a comment question at the end ("Would you let her keep looking away… or stop at 65.1?").
- Do not copy the mid-roll line "99% of people watching aren't subscribed". It is an unverified claim.

### Why it feels written by a person, not AI (measured where possible)

| Trait | Evidence |
|---|---|
| Very short lines | Swim: 6.0 words per sentence, 60% of sentences ≤6 words. Elevator: 5.1 words, 77% ≤6. Ifcape: 8.0 words, 47% ≤6. |
| Present tense, second person | "you/your" appears 78× in 6.4 min (swim), 93× in 7.9 min (elevator). |
| Odd, exact details instead of adjectives | 12 pizzas, floor "13 and a half", 41 exclamation marks, pineapple you hate, a button named Kevin, a noodle named Lance, 12 chess losses. The elevator script has 83 numbers in 8 minutes. |
| Objects that come back | Every named object returns in the ending list. Nothing is decoration. |
| Comic authority figure | Gus ("Everybody's stuck, sweetheart") and Coach Barb ("10 points for volume") each get the last joke. |
| The plan fails on schedule | "That plan lasts until 7:15." The narrator admits the hero is not cool. |
| Feelings are shown, not named | "You watch yourself turn red in it." "Your brain freezes like a video on one bar." Almost no "you feel nervous". |
| The ending turns the obvious reading over | She wasn't ignoring you / wasn't going to Brandon's / picked you on purpose. |
| No narrator commentary | No "little did you know", no morals, no "in this video". The story never stops to explain itself. |

---

## 6. Pacing, voice, music, animation

- **Narration speed (measured from captions):** 160–168 words per minute in all three videos. That is calm, conversational speed, not hype speed.
- **Beat rate:** a new event, joke or line of dialogue every 5–10 seconds (counted on the elevator beat table). A new location or day every 1–3 minutes in the 20-min format.
- **Music (inferred from caption `[music]` tags only):** music is tagged under almost every section, so the bed runs the whole video. I could not identify the tracks. Treat any specific track as unknown.
- **Voice:** one narrator does narration and all dialogue. Dialogue is not marked with "she said"; the line is just spoken ("Which floor?"). I could not verify whether it is a human or a synthetic voice.
- **Animation (from thumbnails and descriptions only):** bright anime/chibi 2D, soft lighting, glow, many colours. Zack's description says "cinematic animation". I did not watch the videos, so cut rate and motion style are not verified.

---

## 7. Conflicts with our locked system: decisions for you

> Crush stories are now a separate niche. The live list of conflicts, defaults and decisions is `yt/crush-clips/CONFLICTS.md` (C1–C9). The table below is the original 2026-12-04 snapshot.

| # | Conflict | My recommendation | Your call |
|---|---|---|---|
| D1 | The Runner only has gi and toga variants. Crush stories happen in elevators, schools, buses. | Add a third wardrobe, **"Everyday"**: cream hoodie, dark jeans, **headband stays on**. Same face, same silhouette. | Approve the new variant? |
| D2 | `visual-style` forbids new protagonists. These stories need a second recurring character. | Design **our own** crush character, clearly different from all four channels (not black hair + bright hoodie, not curly hair + hoops). She is a supporting character, not a second protagonist. | Approve a recurring co-character? |
| D3 | Their thumbnails are bright pink and purple. Our palette is black ≥50%, cream, red, one green. | **Keep our palette.** Set stories at night or in the dark (elevator emergency light, night bus, blackout). Hearts and blush become red `#FF3131`. The "!!" cue is already red. This becomes our look, not a copy of theirs. | Keep the palette, or allow a warm accent? |
| D4 | Default long video is 5 min. Proven lengths are 6–8 min (Curious) and 15–20 min (Zack, Ifcape). | **7 min** for the first 3 videos. It is the shortest length with strong proof. | Set the length. |
| D5 | Romance is not one of our pillars (P1–P6). | Run it as a **P4 extension**: second-person animated stories, with the hidden-truth ending as our brand promise. | Which pillar tag? |
| D6 | Our 30–40 character title rule. Their F2 titles run 50–67 characters. | Keep 30–40 and use short slots. Test one 41–50 title only if you agree. | Keep the rule? |
| D7 | Several competitor stories use 16-year-old characters. | **All characters 18+** (college, first job). Ifcape's college setting proves it works. No suggestive thumbnails at any age. | Confirm 18+. |

---

## 8. Copyable playbook for The Untold Exit

### 8.1 Title templates (30–40 characters)

1. `What If Your CRUSH [one role or situation]?` (F1, proven)
2. `[N] Hours in [place] With Your CRUSH` (F2, proven shape, shortened)
3. `What If Your CRUSH Was Secretly [X]?` (F4, proven, best brand fit)
4. `What If She [did X] on Purpose?` (hidden-truth twist, 🧪 untested)
5. `Why Did She [odd act]?` (our mystery voice, 🧪 untested)

CAPS on 1–2 words. One number when the story has one. Never more than the video delivers.

### 8.2 Thumbnail prompt template (≤70 words, one paragraph)

> 2D flat cartoon, thick black outlines, pitch-black night scene ≥50% of frame. The Runner (cream hoodie, dark-red headband) [shocked / sweating / blushing red], close beside [our crush character], who looks calm and [smiling / looking away]. Setting: [the story's real object, e.g. elevator panel stuck at 13½]. One eye-magnet: [the glowing object]. Red "!!" and small red hearts. Text: "[2 WORDS]" in cream. Clothed, non-suggestive poses.

Pattern rules from `thumbnail-hooks`: the expression gap (he panics, she is calm) is the withheld element. The 2 words complete the title and never repeat it. Usually pattern T2 (shock face + threat) or T6 (anomaly: she is looking at him, he is looking away).

### 8.3 Script beat template (7:00 target, ~1,150 words at 165 wpm)

| Time | Beat | What to write |
|---|---|---|
| 0:00 | hook | One concrete object, then you. "12 pizzas. That's what you're carrying." |
| 0:10 | promise | Her name, two quick facts, then "the only person who ever made you [specific embarrassing thing]." |
| 0:30 | stakes | The trap and the clock, said as a count: "[N] hours. [N×60] minutes. You and [name]." |
| 0:45 | mini-payoff | Your first humiliation, witnessed by her. She laughs, not at you. |
| 1:10 | re-hook | A third party exposes your crush (mom on speaker, friend's text in caps). |
| 1:30 | open loop | "So you make a plan. [3 short rules]. That plan lasts until [time]." |
| 2:00 | montage | "By [time], it's weirdly [cozy/normal]." 4–5 tiny details. She names an object. |
| 3:00 | mini-payoff | A game you keep losing, with a count (14 rounds, 12 games). |
| 3:40 | stakes | The rival appears. One funny detail about him. Her answer is ambiguous. |
| 4:10 | vulnerability | Her fear shows. You stop joking and do one quiet, practical thing. |
| 5:00 | false low | "Maybe [this] is all you get." You accept it. |
| 5:40 | payoff (hidden truth) | "Ask me why [the thing you assumed was random]." She planned it. |
| 6:10 | callback list | She counts your moments on her fingers. Every named object returns. |
| 6:40 | button | The authority figure gets the last joke, repeating their first line. |
| 6:55 | CTA | "If you want more stories like this, subscribe. [callback object] believes in you." Then the one-digit comment question. |

Rules: present tense, "you" throughout, average sentence ≤7 words, at least 40 numbers or named objects, no narrator comments, no named feelings, one rule that breaks at the end ("Rule one." She jumps. "New rule.").

### 8.4 Voice and music settings

- **Narrator:** one calm, warm voice; 160–168 wpm; dialogue spoken plainly, with no "she said".
- **Pauses:** a short stop before each "Ask me why" line and before the final joke.
- **Music:** a soft, licensed or royalty-free bed under the whole video (lo-fi or light piano). Duck it under speech. One sting at the twist. No copyrighted songs (CLAUDE.md §3).
- **Chapters:** a long video gets a chapter block per AGENTS.md rule 10, built from the beat times above.

### 8.5 Five starter ideas (all 18+, all built on a hidden truth)

| # | Title (primary · 2 alts) | Trap and clock | Hidden-truth ending | Thumb text |
|---|---|---|---|---|
| 1 | **What If Your CRUSH Had the ESCAPE CODE?** (39) · Stuck in an ESCAPE ROOM With Your CRUSH? (40) · What If She Kept the Last Code a SECRET? (40) | A 60-minute escape room, a red countdown on the wall. Brand fit: "Exit". | She solved the last lock at minute 12 and kept quiet to stay longer. | SHE KNEW |
| 2 | **What If Your CRUSH Missed the LAST BUS?** (39) · She Missed the LAST BUS on Purpose? (35) · Why Did She Wait for the Last Bus? (34) | You both miss the last bus. 6 miles, 3 hours, walking home at night. | Her friend had offered her a ride. She said no. | 6 MILES |
| 3 | **What If Your CRUSH Got the Wrong PHONE?** (39) · What If You Woke Up With HER PHONE? (35) · 24 Hours With Your CRUSH's PHONE (32) | Identical phones swapped at a café. 24 hours until you can trade back. You never unlock hers. | Her lock-screen reminder says your name. She swapped them on purpose. | DON'T UNLOCK |
| 4 | **What If the LIGHTS Died on Your CRUSH?** (38) · 8 Hours in the Dark With Your CRUSH (35) · What If She Was Scared of the DARK? (35) | Campus blackout during finals. 8 hours in the library. | She studied there every night because you did. | 8 HOURS |
| 5 | **Locked in the MUSEUM With Your CRUSH?** (37) · What If Your CRUSH Hid in the MUSEUM? (37) · 12 Hours. One Museum. Your CRUSH. (33) | A class trip. You both miss the closing call. 12 hours until the guard returns. | She knew the closing time and didn't move. | DON'T TOUCH |

Next step for any of these: type `/crush` (skill `crush-story`). These 5 ideas and the 10 concepts from `yt/crush-clips/What If Channels crush analysis.html` are merged into one ranked list in `.agents/skills/crush-story/references/idea-bank.md`. The skill runs on the D1–D7 recommendations as defaults until you decide.

**Companion file:** `yt/crush-clips/What If Channels crush analysis.html` covers the thumbnail system, premise machine, swim-video dissection and pre-publish checklist. Its beats and checklist are in `.agents/skills/crush-story/references/story-engine.md`.

---

## 9. Policy check (AGENTS.md §4 rule 0)

- ✅ Read-only API calls and public captions only. No cookies, no bot-check workaround. The 429 was a rate limit; I stopped after one retry.
- ✅ No competitor characters, names, art or lines are reused. Only structures are copied. The quoted hooks are short and used as evidence.
- ✅ All starter ideas use adult characters and non-suggestive thumbnails (D7). This avoids the child safety and sexual-thumbnail risks seen in the cluster.
- ✅ Titles match the planned stories. Each hidden truth is paid off in the video.
- ⚠️ `madeForKids` is not decided here. Zack declares a 13+ audience; ours must be set by you per video, never guessed.
- ⚠️ Ratios on weeks-old channels overstate what we should expect. They prove the format, not a result for us (`trend-report` pitfall).
- Nothing uploaded, scheduled, commented or committed.
