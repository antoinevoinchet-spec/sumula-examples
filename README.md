# Sumula context file examples

Sumula for Chrome is a free Chrome extension that turns a YouTube coding tutorial into one Markdown file for your coding agent (Claude Code, Cursor, Codex or any agent that reads Markdown), with what the video says and the code shown on screen, each code block labelled with where it was found.

This repository holds examples: real files written by Sumula for Chrome, and a small Claude Code skill that teaches your agent to read them. The extension's source code is not in this repository.

## Why a transcript is not enough

Coding tutorials show their code on screen, and the instructor rarely reads it aloud. I measured it on 20 videos in December 2026, with version 1.0.3:

| Method | Exact items found (code blocks, commands, file names) |
| --- | --- |
| YouTube transcript alone | 24 in total, a median of 1 per video |
| Sumula file | about 214 to 245, depending on the run |
| Gemini without Sumula | 306 in one run |

In that run, Gemini on its own found more than Sumula. The method, the limits and that result are on https://sumula.dev/proof.

Corrected on 22 December 2026: the first version of this table gave 35, about 200 to 227, and 272. The correction widened the gap in Gemini’s favor. Details on the [Proof page](https://sumula.dev/proof).

## What is a Sumula context file?

One Markdown file per video. It starts with the source and how the file was compiled, then a short block for your coding agent, then what the video says and shows, laid out by type: Build, Reference, Decision or Brief.

Every step or item that holds code says where the code came from:

- `(verified in transcript)`: found in YouTube's automatic transcript.
- `(from the description, written by the video's author)`, or the same mark for subtitles: found in text the video's author wrote, which proves nothing about its safety.
- `(screen, model-reported)`: read from the screen by the model, not verified. Your agent is told to check these blocks before relying on them.

With version 1.1, "Verify on frames" checks code read from the screen against still pictures of the video. The mark then says `verified on frame`, `mismatch on frame` or `not visible on frame`, with the frame number and the time.

## Examples

Nothing was edited: the content of each file is exactly as Sumula wrote it. The videos and their code belong to their authors; each file links to its video.

| Video | Channel | Type | Sumula for Chrome | Compiled | File |
|---|---|---|---|---|---|
| [Bun in 100 Seconds](https://www.youtube.com/watch?v=M4TufsFlv_o) | Fireship | Build | before 1.0.2 | 2026-12-06 | [examples/sumula-bun-in-100-seconds-M4TufsFlv_o.md](https://github.com/antoinevoinchet-spec/sumula-examples/blob/main/examples/sumula-bun-in-100-seconds-M4TufsFlv_o.md) |

## How to use it

1. Add the extension, then a free Gemini API key from Google AI Studio. The key stays in your browser.
2. Open a YouTube coding video, click the Sumula icon, pick a suggested goal or write your own, then click Compile.
3. Copy the file, download it, or save it into your project folder, for example in `docs/sumula/`.
4. Point your agent at it before it starts: `@` and the path in Claude Code, `@` and the name in Cursor, `@` or `/mention` in Codex. With any other agent that reads Markdown, give it the path of the file.

To teach Claude Code the format, copy the folder `skill/read-sumula-context-file/` into `~/.claude/skills/` (all your projects) or into `.claude/skills/` in one project.

## Limits

- Code read from a screen can be wrong. An earlier check by eye, on 29 November 2026, found 3 invented blocks out of 15 read from the screen alone.
- Past 45 minutes, a whole video is compiled from its transcript only; compile a part of 45 minutes or less to have its screen read.
- You need Chrome or Microsoft Edge on a computer, and your own Gemini API key. In Edge, install Sumula from the Chrome Web Store; it is not on Edge Add-ons yet.

## Privacy

No Sumula account and no analytics in the extension. The video link, its details and your goal, and sometimes its transcript and pictures of the video, go to Google's Gemini API with your own key. Sumula itself receives nothing, unless you decide to send an error report. Details: https://sumula.dev/privacy

## Get Sumula for Chrome

- [Add to Chrome, free](https://chromewebstore.google.com/detail/choamkkhdahabnmdadoklkioicbffocm?utm_source=github&utm_medium=repo&utm_campaign=examples)
- [sumula.dev](https://sumula.dev/?utm_source=github&utm_medium=repo&utm_campaign=examples)
- Built by Antoine Voinchet, in France. Contact: contact@sumula.dev

## License

The skill in `skill/read-sumula-context-file/` and this README are released under the MIT License: see [LICENSE](https://github.com/antoinevoinchet-spec/sumula-examples/blob/main/LICENSE).

The files in `examples/` quote third-party videos. The code and words they contain belong to the videos' authors and are not covered by this license.
