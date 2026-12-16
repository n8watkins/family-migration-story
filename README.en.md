# Family Migration Story

[Türkçe](README.md) · **English**

**Give Claude your family tree.
It researches every place your ancestors lived, in their own time, writes a report with sources, and tells your family's migration as a narrated map video.**

`family-migration-story` is a skill and plugin for [Claude Code](https://code.claude.com), written by [Fatih Kadir Akın](https://github.com/f/family-migration-story).
This fork adds fixes for older American trees and this page.
It accepts a GEDCOM file exported from Ancestry, MyHeritage or FamilySearch, a Turkish e-Devlet family record PDF, or a list you type yourself.

![From the sample video: the route from Selanik to İzmir](docs/ornek-rota.gif)

<sub>The people in the pictures are invented. The places, dates and sources are real.</sub>

## What it makes

1. **Research file** (`research/dossier.json`): each place the family lived, researched for the years they were there. Every finding has a source and a confidence grade.
2. **HTML report** (`report.html`): where the family came from, the people by generation, each place then and now, a timeline, open questions and the sources.
3. **Map video** (`video/out/*.mp4`): routes drawn on a map, period photographs and narration, made on your own computer with [Remotion](https://www.remotion.dev).

## Install

```bash
claude plugin marketplace add n8watkins/family-migration-story
claude plugin install family-migration-story@family-migration-story
```

Then restart Claude Code, or type `/reload-plugins` in an open session.

| For | You need |
|---|---|
| Everything | An up-to-date Claude Code with web search on |
| Research and report | Python 3.10+ |
| Video | Node.js 20+, ffmpeg, zsh, [uv](https://docs.astral.sh/uv/) and about 5 GB of free disk space |

The author recommends Claude Opus 5.5 with `xhigh` effort, and the skill asks for both by itself.

## Use

Give Claude Code your tree and say what you want:

- "Research where the family in `family.ged` came from and write a report with sources. No video for now."
- "My grandmother's family farmed in western New York and moved to California in the 1930s. Here are the names and birth years. Make a migration video in English."

You can also call the skill directly with `/family-migration-story`.
The work goes in stages (tree, research, report, story, video), and each stage leaves files the next one reads, so you can stop and carry on later.

## How sure is each finding?

| Grade | Meaning |
|---|---|
| documented | A primary or solid secondary source says so |
| probable | The sources point strongly to it |
| family tradition | Told in the family or the town, not documented |
| speculative | A reasonable guess, labeled as one |

## English narration

The built-in voice is Turkish.
For English, the video step uses the voices that come with macOS (`npm run vo -- --engine say --voice Samantha`).
On Linux and Windows there is no English voice yet, but you can make the same video with captions and no voice (`npm run vo -- --engine captions`).

## Privacy

A family tree holds the names, birth dates and birthplaces of living people.

- Searches use places, years and topics, not names.
- Looking a person up by name (passenger lists, FamilySearch and so on) happens only if you say yes.
- The voice and the speech check run on your computer.
- The report and video stay on your computer unless you ask for them to be uploaded.

Your tree is still part of your conversation with Claude.

## Limits

- This is a research helper, not a certified pedigree. Check important findings against the sources in the report.
- Some archives block automated access. The skill gives you links to open in a browser instead.
- The map shows today's borders. Dotted routes are representative.

## License

The code is [MIT](LICENSE).
Remotion has its own license: free for individuals and small teams, paid for larger companies ([remotion.dev/license](https://www.remotion.dev/license)).
The yazgi-tts-1 model is Apache-2.0, faster-whisper is MIT, and Natural Earth map data is public domain.
Wikimedia Commons pictures keep their own licenses, and each video credits them.
