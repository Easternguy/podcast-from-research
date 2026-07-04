# podcast-from-research

**A Hermes agent skill that turns any topic into a private deep-dive podcast — researched, generated, and filed into your personal knowledge base.**

Say *"create a podcast on quantum error correction"* and the agent:

1. **Researches the topic from 20 angles** — using a coverage matrix that forces breadth (foundations, state of practice, failures & controversies, hidden adjacent angles, technical depth spikes, the frontier, and learning accelerators), a discovery pre-pass that mines existing syllabi/taxonomies so you get the sub-areas you didn't know to ask about, and an adversarial gap check before any research runs.
2. **Builds a NotebookLM notebook** from the 20 research docs plus a generated *episode production brief* — a steering source that smuggles a full episode arc past NotebookLM's ~500-character customization limit.
3. **Generates a steered Audio Overview** (`--format deep-dive --length long` + a five-lever instruction: length, audience, structure, coverage, style), with a duration quality gate and a one-retry policy.
4. **Delivers a genuine MP3** (NotebookLM's downloads are secretly M4A — the skill re-encodes) plus a cross-source synthesis document as post-listen study notes.
5. **Ingests everything into [GBrain](https://github.com/garrytan/gbrain)** — so weeks later you can ask your agent "what were the key frameworks in that episode about X?" and get grounded answers.

Built for learning: the episode teaches instead of summarizing, and the research outlives the audio.

## Requirements

| Dependency | What for | Install |
|---|---|---|
| [Hermes agent](https://github.com/NousResearch/hermes-agent) | The agent that runs this skill | your existing setup |
| Google account with [NotebookLM](https://notebooklm.google.com) | Audio Overview generation | free tier works; limits follow your plan |
| [notebooklm-py](https://pypi.org/project/notebooklm-py/) | Unofficial NotebookLM CLI | `pip install "notebooklm-py[browser]"` + `playwright install chromium` + `notebooklm login` |
| [GBrain](https://github.com/garrytan/gbrain) | Local knowledge base | `bun install -g github:garrytan/gbrain` + `gbrain init --pglite` (needs [bun](https://bun.sh); embedding key auto-detected from `OPENAI_API_KEY` / `ZEROENTROPY_API_KEY` / `VOYAGE_API_KEY`) |
| ffmpeg | Duration checks + MP3 re-encode | your package manager |
| Web search + page extraction | The research phase | whatever backend your Hermes agent is configured with |

**The skill checks and installs its own dependencies on first run** — you only need to complete the browser login for NotebookLM and have one embedding API key in your environment for GBrain.

## Install

Copy `SKILL.md` into your Hermes agent's skills directory as `podcast-from-research`, per your agent's skill-loading convention.

## Usage

```
create a podcast on <topic>
create a podcast on <topic> in Spanish     # research stays English, audio in Spanish
generate an audio deep-dive on <topic>
```

For very broad topics the skill proposes a 2–3 episode series (Foundations / Practice & Failure / Frontier) instead of cramming one episode.

**What you get per topic** (under `/opt/data/deep-research/<topic-slug>/`):

```
00-topic-map.md            # angle index + top-10 insights (knowledge-base entry point)
00-episode-brief.md        # the NotebookLM steering source
01-*.md … 20-*.md          # the 20 research documents
notebooklm-synthesis.md    # cross-source synthesis = post-listen study notes
podcast.mp3                # the episode (genuine MP3, ~20+ min)
```

## Optional add-ons

- **[Self-hosted podcast RSS feed](docs/optional-rss-feed.md)** — serve episodes to your phone's podcast app from any small HTTP server (includes the full feed template and a list of hard-won RSS pitfalls: UTC pubDates, GUID rules, why you must never parse-and-rewrite the feed XML, and more).
- **[Episode cover art](docs/optional-artwork.md)** — generate square cover art with any text-to-image API and embed it during the MP3 re-encode (includes the traps: APIs that return JPEG bytes with a PNG name, aggressive artwork caching in podcast apps, why "no text in the image" is a hard rule).

## Notes & limitations

- notebooklm-py is an **unofficial** client — Google can change NotebookLM at any time. Install the latest version and update it (`pip install -U "notebooklm-py[browser]"`) if generation commands start failing.
- Audio generation takes **12–20 minutes** for a 21-source notebook. The skill backgrounds the wait.
- Episode length is steered, not guaranteed — the quality gate regenerates once if the output is under 15 minutes, then ships the longer of the two.
- Research quality gates the podcast quality: the skill enforces a per-document template (named frameworks, hard numbers, concrete cases) because NotebookLM cannot invent specificity that isn't in the sources.

## Credits

Built on [notebooklm-py](https://pypi.org/project/notebooklm-py/) and [GBrain](https://github.com/garrytan/gbrain).

## Support

If this skill saved you time or taught you something, you can [buy me a coffee](https://buymeacoffee.com/Hessamsh) ☕

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?logo=buymeacoffee)](https://buymeacoffee.com/Hessamsh)

## License

[MIT](LICENSE)
