# transcribe.so Plugin for Grok Build

Find who said what and exactly when in a video, podcast or recording, directly from Grok Build.

This plugin connects Grok Build to [transcribe.so](https://transcribe.so) through its hosted MCP server. Paste a YouTube link, a podcast episode or a link to a media file, and Grok gets a transcript with speaker labels, timestamps, chapters, highlights and cited answers. It can also make subtitle files and short captioned clips.

The plugin is published by SUNMOON.CO PTE. LTD., the company behind transcribe.so.

## Installation

1. Install Grok Build and sign in (see the [Grok Build docs](https://docs.x.ai/build/overview)).
2. Start Grok Build by running `grok`, then open the marketplace with `/marketplace`.
3. Find **transcribe-so** in the list and press `i` to install it.
4. Open the MCP servers tab with `/mcp`, select **transcribe-so**, and press `i` to sign in.
5. Once transcribe-so shows **ready**, ask Grok something like "who said what in this video" with a link.

## Sign-in

Sign-in uses OAuth in your browser. You sign in to your own transcribe.so account, or create one on the same page. There is no API key to paste, and the plugin stores no credentials.

## Billing

- Price quotes are free. `getQuote` and `getClipQuote` start nothing and use nothing from your account.
- The paid tools are `transcribe`, `retryTranscription` and `renderClip`. They use the hours included in your transcribe.so plan, or your account balance.
- Before a paid job, Grok shows you the quote and waits for your go-ahead unless you already gave it a limit.
- Every paid call takes a `max_charge_usd` ceiling. If the real figure is higher, the server refuses the call and nothing is started.
- Plans and prices are listed at [transcribe.so/pricing](https://transcribe.so/pricing).

## Skills

| Skill | What it does |
|---|---|
| `transcribe-audio` | Submits a recording from a YouTube link, a podcast or platform page, a direct media link or a local file, with a free quote first |
| `get-transcript` | Reads a finished transcription: chapters, speaker-labelled segments, quotes with timestamps, subtitles, clips and cited answers |

## Network endpoints and permissions

- The plugin declares one remote MCP server, `https://transcribe.so/mcp` (HTTP). It runs no local process.
- It has no hooks and no commands, and it reads no local files, environment variables or tokens.
- The only credential is the OAuth sign-in to your own transcribe.so account.

## Privacy

Privacy policy: [transcribe.so/privacy-policy](https://transcribe.so/privacy-policy)

## Support

Email [support@transcribe.so](mailto:support@transcribe.so).

## License

MIT. Copyright (c) 2026 SUNMOON.CO PTE. LTD. See [LICENSE](LICENSE).
