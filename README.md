# Sumula context file examples

Real files written by Sumula for Chrome, and a small Claude Code skill that teaches your agent to read them.

Sumula for Chrome turns a YouTube coding tutorial into a file your coding agent can build from. Sumula reads what the video says and what it shows on screen (code, commands, file names) and writes one Sumula context file, in Markdown, for Claude Code, Cursor or Codex.

## What is a Sumula context file?

One Markdown file per video. It starts with the source and how the file was compiled, then a short block for your coding agent, then what the video says and shows, laid out by type: Build, Reference, Decision or Brief.

Every code block says where it comes from:

- `(verified in transcript)`: found in YouTube's automatic transcript.
- `(from the description, written by the video's author)`, or the same mark for subtitles: found in text the video's author wrote.
- `(screen, model-reported)`: read from the screen only. Your agent is told to check these blocks before relying on them.

**Why not just the transcript?** A transcript only has what was said. In a coding tutorial, the code is on the screen and is rarely read out loud. Sumula gives your agent both, and marks which is which, so it knows what to double-check.

Videos longer than 45 minutes are compiled from the transcript only: on-screen code is not read.

## Examples

Nothing was edited: the content of each file is exactly as Sumula wrote it. The videos and their code belong to their authors; each file links to its video.

| Video | Channel | Type | Sumula for Chrome | Compiled | File |
|---|---|---|---|---|---|
| [Bun in 100 Seconds](https://www.youtube.com/watch?v=M4TufsFlv_o) | Fireship | Build | before 1.0.2 | 2026-12-06 | [examples/sumula-bun-in-100-seconds-M4TufsFlv_o.md](examples/sumula-bun-in-100-seconds-M4TufsFlv_o.md) |

## Use a file with your coding agent

1. In Sumula for Chrome, use Copy, Download or Save to project.
2. Put the file in your project, for example in `docs/sumula/`.
3. Ask your agent to read it before it starts: Claude Code, Codex, Cursor or any agent that reads Markdown.

To teach Claude Code the format, copy the folder `skill/read-sumula-context-file/` into `~/.claude/skills/` (all your projects) or into `.claude/skills/` in one project.

## Get Sumula for Chrome

- [Add to Chrome, free](https://chromewebstore.google.com/detail/choamkkhdahabnmdadoklkioicbffocm?utm_source=github&utm_medium=repo&utm_campaign=examples)
- [sumula.dev](https://sumula.dev/?utm_source=github&utm_medium=repo&utm_campaign=examples)

Needs a free Gemini API key from Google AI Studio. No account. Nothing goes to Sumula unless you choose to send an error report.

## License

The skill in `skill/read-sumula-context-file/` and this README are released under the MIT License: see [LICENSE](LICENSE).

The files in `examples/` quote third-party videos. The code and words they contain belong to the videos' authors and are not covered by this license.
