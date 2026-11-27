# The Clock That Stopped at 9:14 — YouTube Upload Package

**Pine Hollow Files — Case 001** · title, description, tags, thumbnail prompt, settings and schedule

| Item | Value |
|---|---|
| Episode | EP001 — The Clock That Stopped at 9:14 |
| Video file | `video_1/export/EP001_final.mp4` (13:27, 1080p, 24 fps, stereo, −13 LUFS) |
| Captions file | `video_1/07-edit/EP001_captions.srt` |
| Thumbnail file | `video_1/export/EP001_thumbnail.jpg` (to make — see [section 4](#4-thumbnail)) |
| Target audience | United States, adults 25–54 |
| Publish | **Saturday 6:00 PM US Eastern = Sunday 5:00 AM (UTC+6)** |

---

## 1. Before you upload

1. **Watch the whole video once with sound** — in Windows Media Player or VLC (VS Code's preview plays no sound).
2. **Make the thumbnail** — [section 4](#4-thumbnail).
3. **Confirm your ElevenLabs plan is paid** — monetized videos need a commercial-use plan.
4. **Fill in the license log** — `video_1/10-rights/license-log.md` (voice: ElevenLabs + plan; images: Gemini; music: original, synthesized; edit: ffmpeg).
5. Optional: regenerate **shot 58** (currently reuses shot 18's watch image).

---

## 2. Title

**Final title — 55 characters**

```text
The Clock That Stopped at 9:14 | A Murder Mystery Story
```

### Backup titles (for A/B testing or later changes)

| Title | Chars | Use when |
|---|---|---|
| The Clock That Stopped at 9:14 \| Small Town Murder Mystery | 58 | To lean on the "small town" search phrase |
| 41 Clocks Kept Ticking. One Didn't. \| Murder Mystery Story | 58 | Stronger curiosity hook |
| The Clock That Stopped at 9:14 \| Detective Mystery Story | 56 | Safest if the word "murder" ever limits ads |

*If YouTube Studio offers "Test & compare" for titles or thumbnails, use it with the main title and the first backup.*

---

## 3. Description

Paste exactly as written. The first two lines are what viewers see before "more", and they contain the main keyword.

**Final description — 1,200 characters**

```text
Forty-one clocks were still ticking when they found him. Only his pocket watch had stopped — at 9:14.
A small-town murder mystery story: in a 1996 Minnesota blizzard, Detective Mara Quinn has one night to find out who is lying about the last minute of a watchmaker's life.

A nephew who inherits everything. A diner owner who wanted his building. An apprentice who found the body. Three people with something to hide — and one stopped watch that doesn't lie.

Pine Hollow Files is a series of original detective mystery stories, told by a narrator: dark, slow-burn whodunits for adults who love crime thriller storytelling. Follow the clues, pick your suspect, and see if you can solve the case before Mara does.

🕰 Pine Hollow Files — Case 001
🔔 Subscribe for the next case.

00:00 The stopped watch
00:33 The blizzard call
03:21 Three secrets
07:14 The wrong man
09:43 Winding the clocks
12:27 Never late

This story is a work of fiction. All characters, places, and events are invented. Any resemblance to real people or events is coincidental.
Visuals and narration were created with the help of AI tools and edited by a human. Music: original score.

#murdermystery #mysterystory #detectivestory
```

*Chapter times come from the real narration lengths. Keep the first chapter at 00:00 so YouTube shows chapters.*

---

## 4. Thumbnail

### Step A — Generate the image (Gemini)

1. Open a new Gemini chat.
2. Attach **`video_1/assets/references/mara_front.jpg`** (first) and **`video_1/04-shots/assets/hook/18.jpg`** (second — the correct watch).
3. Paste the prompt below. Set 16:9. Generate 4–6 times and keep the best.

**Thumbnail image prompt**

```text
Use the first attached image as the identity reference for Detective Mara Quinn: keep her exact face, the thin scar through her LEFT eyebrow, grey-green eyes, faint freckles, dark brown hair in a low ponytail, long charcoal wool coat and mustard-yellow knit scarf. Use the second attached image as the reference for the gold pocket watch.

YouTube thumbnail, 16:9. Tight close-up of Mara's face on the LEFT third of the frame, suspicious narrowed eyes looking toward the camera. She holds up the broken gold pocket watch near her face: cream dial, shattered glass, hands stopped at 9:14, crown pulled out. Behind her: a dark wall of antique clocks inside a watch shop at night, snow at the frosted window, softly out of focus.

Strong contrast, dramatic warm rim light on her face, mustard-yellow accent, deep shadows. Keep the RIGHT third of the image clean and dark (empty space for text added later). Must read clearly at small phone size. Cinematic 35mm film still, 1996, realistic skin texture.

No text, no letters, no numbers on screen, no logos, no watermark, no gore.
```

**Check before you keep it:** same face as Mara's reference · scar on her **left** eyebrow · mustard scarf · the watch reads about 9:14 · the right third is empty and dark · no AI-made text anywhere.

### Step B — Add the text (Canva)

| Setting | Value |
|---|---|
| Canvas | 1280 × 720 px (YouTube thumbnail) |
| Text | **THE WATCH LIED** — two lines: "THE WATCH" / "LIED" |
| Position | Right third, vertically centered |
| Font | Anton, Bebas Neue or Montserrat ExtraBold (tall, bold, condensed) |
| Color | "THE WATCH" white · "LIED" mustard yellow `#E0A64B` |
| Size | Text block about 1/3 of the image height |
| Readability | Thin dark outline or drop shadow so it reads on a phone |
| Export | JPG, under 2 MB → `video_1/export/EP001_thumbnail.jpg` |

**Other text options:** ONE CLOCK STOPPED · WHO STOPPED IT? (The title already says 9:14, so the thumbnail should add something new.)

---

## 5. Tags, hashtags and pinned comment

**Tags — 402 / 500 characters** (YouTube Studio → Show more → Tags)

```text
murder mystery story, detective mystery stories, small town mystery stories, mystery story narration, mystery stories to fall asleep to, detective stories to fall asleep to, short mystery stories for adults, crime thriller story, dark mystery storytelling, detective short stories audio, whodunit, fictional crime story, mystery story, detective story, Pine Hollow Files, The Clock That Stopped at 9:14
```

**Hashtags** (already at the end of the description)

```text
#murdermystery #mysterystory #detectivestory
```

**Pinned comment** (post right after the video goes public, then pin it)

```text
Three suspects, one stopped watch. Who did YOU suspect first — Ronnie, Joyce, or Tess? Tell me before the reveal at 9:43 🕰
```

---

## 6. YouTube Studio settings

| Setting | Choose |
|---|---|
| Video | `video_1/export/EP001_final.mp4` |
| Title / Description / Thumbnail | Sections 2, 3 and 4 |
| Playlist | Create "Pine Hollow Files" and add the video |
| Audience | No, it's not made for kids |
| Altered or synthetic content | **Yes** |
| Tags | Section 5 |
| Language | English |
| Caption certification | None |
| Category | Film & Animation |
| Comments | On — sort by Top |
| Subtitles (optional) | Upload `video_1/07-edit/EP001_captions.srt` — English (United States) |
| End screen | Subscribe element + "Best for viewer" video |
| Visibility | **Unlisted** first → watch it on YouTube → then **Schedule** |

---

## 7. When to publish (US audience)

Best: **Thursday–Saturday at 6:00 PM US Eastern** (3:00 PM Pacific). YouTube needs 1–3 hours to start recommending a new video, so it is ready for the US evening peak (8–11 PM).

| US Eastern (publish) | US Pacific | Your time (UTC+6) |
|---|---|---|
| Thu 6:00 PM | Thu 3:00 PM | Fri 5:00 AM |
| Fri 6:00 PM | Fri 3:00 PM | Sat 5:00 AM |
| **Sat 6:00 PM ← recommended** | Sat 3:00 PM | **Sun 5:00 AM** |
| Sun 5:00 PM | Sun 2:00 PM | Mon 4:00 AM |

*From March 14, 2027 the US is on daylight time: the gap becomes 10 hours (6:00 PM Eastern = 4:00 AM your time).*

**How:** Visibility → Schedule → pick the date and 6:00 PM → set the time zone in that box to **(GMT-05:00) Eastern Time – New York** → Save.

### Shorts around the release

| When | Short |
|---|---|
| Thursday (2 days before) | Short 1 — Teaser |
| Saturday, ~2 hours after the episode | Short 2 — Clue (link the episode as related video) |
| Tuesday | Short 3 — Character |

Scripts: `video_1/09-shorts/shorts-scripts.md`

---

## 8. Keyword research (YouTube search, United States)

| Role | Keyword | Why |
|---|---|---|
| **Main** | murder mystery story | Strong US search phrase, exact fit |
| Secondary | detective mystery stories | Detective + clues format |
| Secondary | small town mystery stories | Pine Hollow setting |
| Secondary | mystery story narration | Narrated format |
| Long-tail | mystery / detective stories to fall asleep to | Large US night-time audience for narrated stories |
| Long-tail | short mystery stories for adults · dark mystery storytelling · crime thriller story | Length and tone |
| **Avoid** | Minnesota murders · cold case · unsolved mysteries · true crime | About **real** cases — misleading for fiction, can be flagged |

---

## 9. After publishing

- **First hour:** post and pin the comment; reply to early comments.
- **Day 3–7:** YouTube Studio → Analytics → Reach. If impressions click-through rate is **under 4%**, change the thumbnail or switch to a backup title.
- **Traffic source → YouTube search:** note which search terms brought viewers and reuse them in the next episode.
- **Audience → "When your viewers are on YouTube":** after a few uploads, move the publish time just before your viewers' busiest hours.

---

## 10. Channel description (one-time setup)

YouTube Studio → **Customization → Basic info → Description** (830 / 1,000 characters):

```text
Original murder mystery stories, narrated — set in the snowbound small town of Pine Hollow, Minnesota.

Every episode is a new case: a dark, slow-burn detective mystery story with real clues, real suspects, and a twist you can solve before the detective does. Follow Detective Mara Quinn and Deputy Eli Booker through the Pine Hollow Files — small-town crime thrillers for adults who love whodunits, mystery story narration, and detective stories to fall asleep to.

🕰 New case every Saturday · 6 PM Eastern
🔎 Listen closely. Every clue matters.
🔔 Subscribe and start with Case 001: The Clock That Stopped at 9:14.

All stories, characters, and places are fictional. Any resemblance to real people or events is coincidental. Visuals and narration are created with the help of AI tools and written, edited, and directed by a human.
```

**Channel keywords** (YouTube Studio → Settings → Channel → Keywords):

```text
murder mystery stories, detective mystery stories, mystery story narration, small town mystery, crime thriller stories, whodunit, detective stories to fall asleep to, fictional crime stories, Pine Hollow Files
```

*Only promise "every Saturday" if you can keep that schedule — change the line to "New cases every month" if not.*
