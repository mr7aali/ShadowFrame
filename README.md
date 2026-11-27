# AI Crime Thriller YouTube Channel

Original English-language fictional crime-thriller videos: **14-minute narrated episodes** plus Shorts, made with AI tools and reviewed by a human before publishing.

> Tool names are examples, not endorsements. Check current pricing, commercial-use terms, and YouTube policies before committing.

## Studio app

[studio/](studio/README.md) is a local Next.js + MongoDB app that sits on top of this repo. It tracks each episode's pipeline, fills and copies prompts, and holds a shot board for uploading and approving images. Run `npm run db`, `npm run seed` and `npm run dev` inside `studio/`.

## Guides — what to do (checklists)

| #   | Guide                                                           | Covers                                                        |
| --- | --------------------------------------------------------------- | ------------------------------------------------------------- |
| 00  | [AI workflow diagram](guides/00-ai-workflow-diagram.md)         | **Start here:** the whole process and which AI does each step |
| 01  | [Channel strategy](guides/01-channel-strategy.md)               | Format decisions, U.S. audience, brand                        |
| 02  | [Characters](guides/02-characters.md)                           | Character creation, consistency, cast size                    |
| 03  | [Story and script](guides/03-story-and-script.md)               | 14-min structure, word budget, script QC                      |
| 04  | [Pre-production](guides/04-pre-production.md)                   | Scenes, shot lists, continuity                                |
| 05  | [Video production](guides/05-video-production.md)               | AI images and video clips, visual QC                          |
| 06  | [Voice and audio](guides/06-voice-and-audio.md)                 | Narrator voice, dialogue, music, SFX                          |
| 07  | [Editing](guides/07-editing.md)                                 | Assembly, captions, grading, final review                     |
| 08  | [Publishing](guides/08-publishing.md)                           | Thumbnail, title, metadata, upload, timing                    |
| 09  | [Policy and monetization](guides/09-policy-and-monetization.md) | Copyright, disclosure, ad-friendliness                        |
| 10  | [Analytics](guides/10-analytics.md)                             | Post-release review                                           |
| 11  | [Workflow and launch](guides/11-workflow-and-launch.md)         | Principles, pipeline, folders, launch, definition of done     |

## Prompts — copy, fill the `[BRACKETS]`, paste

**Script pipeline** (run in order):

1. [Idea generator](prompts/script/01-idea-generator.md)
2. [Outline](prompts/script/02-outline.md)
3. [Script writer](prompts/script/03-script-writer.md)
4. [Editor pass](prompts/script/04-editor-pass.md)
5. [Visual notes / shot list](prompts/script/05-visual-notes.md)
6. [Shorts](prompts/script/06-shorts.md)

**Images and video:**

- [Character reference sheet](prompts/character-reference-sheet.md)
- [Location reference](prompts/location-reference.md)
- [Video shot](prompts/video-shot.md)
- [Thumbnail](prompts/thumbnail.md)

**Voice:**

- [Voice design / sample](prompts/voice-sample.md)
- [Narration delivery direction](prompts/narration-direction.md)

**Packaging:**

- [Title and description](prompts/title-and-description.md)

## Templates — fill in per character / episode

- [Character Bible](templates/character-bible.md)
- [Scene breakdown + continuity sheet](templates/scene-breakdown.md)
- [Episode scorecard](templates/episode-scorecard.md)
- [Used premises log](templates/used-premises.md)

## Worked example

- [video_1 — EP001 "The Clock That Stopped at 9:14"](video_1/README.md): a complete episode with every prompt filled in, the final script, 66 shot prompts, voice, music, edit plan, packaging, and Shorts.

## Order of work

1. Guides 01–02 once: set up the channel and lock the characters.
2. For every episode: script pipeline → guides 04 → 05 → 06 → 07 → 08.
3. After release: guide 10 and the scorecard.

**_Second Footprint_**
