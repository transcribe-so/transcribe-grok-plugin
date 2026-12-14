# Transcribe so plugin for Grok

Find who said what and exactly when in a video, podcast or recording, directly from Grok.

This plugin connects Grok to [Transcribe so](https://transcribe.so) through its hosted MCP server. Paste a YouTube link, a podcast episode or a link to a media file, and Grok gets a transcript with speaker labels, timestamps, chapters, highlights and cited answers. It can also make subtitle files and short captioned clips.

The plugin is published by SUNMOON.CO PTE. LTD., the company behind Transcribe so.

## Install

### Grok Build terminal UI

1. Install the plugin from this repository:

   ```bash
   grok plugin install transcribe-so/transcribe-grok-plugin --trust
   ```

2. Start `grok`, open `/mcps`, select **transcribe-so** and press `i` to sign in.
3. Once transcribe-so is ready, ask Grok something like "who said what in this video" with a link.

### Grok Build Agents Window

1. Open **Customize** in the sidebar, find **Transcribe so** and select **Install**. Until the marketplace listing is live, add it as a local plugin instead:

   ```bash
   git clone https://github.com/transcribe-so/transcribe-grok-plugin ~/.cursor/plugins/local/transcribe-so
   ```

   then run **Developer: Reload Window** and open **Customize** to check that it loaded.
2. Follow the sign-in prompt for the **transcribe-so** server and approve the access.

### Grok Bot

1. Open **Plugins**, search for **Transcribe so** and click **Add**. Until the marketplace listing is live, ask your bot to add the custom MCP server `https://transcribe.so/mcp` and click **Add it**.
2. Click **Authenticate** (or **Authorize** on the card in the chat), sign in to Transcribe so and approve the access.

### Grok on grok.com

1. Go to [grok.com/connectors](https://grok.com/connectors), click **New Connector**, then select **Custom**.
2. Enter `https://transcribe.so/mcp`, sign in to Transcribe so and approve the access.

## Sign-in

Sign-in uses OAuth in your browser. You sign in to your own Transcribe so account, or create one on the same page. There is no API key to paste, and the plugin stores no credentials.

## Try it

After sign-in, ask for a free quote first, for example "How much would it cost to transcribe https://www.youtube.com/watch?v=..." Grok calls `getQuote`, which starts no job and uses nothing from your account.

## Billing

- Price quotes are free. `getQuote` and `getClipQuote` start nothing and use nothing from your account.
- The paid tools are `transcribe`, `retryTranscription` and `renderClip`. They use the hours included in your Transcribe so plan, or your account balance.
- Before a paid job, Grok shows you the quote and waits for your go-ahead unless you already gave it a limit.
- Every paid call takes a `max_charge_usd` ceiling. If the real figure is higher, the server refuses the call and nothing is started.
- Plans and prices are listed at [transcribe.so/pricing](https://transcribe.so/pricing).

## Skills

| Skill | What it does |
|---|---|
| `transcribe-audio` | Submits a recording from a YouTube link, a podcast or platform page, a direct media link or a local file, with a free quote first |
| `get-transcript` | Reads a finished transcription: chapters, speaker-labelled segments, quotes with timestamps, subtitles, clips and cited answers |

## Network endpoints and permissions

- The plugin declares one remote MCP server, `https://transcribe.so/mcp` (streamable HTTP, OAuth). `mcp.json` declares it for Grok Build and Grok Bot, and `.mcp.json` declares the same server for older terminal UI versions. It runs no local process.
- It has no hooks and no commands, and it reads no local files, environment variables or tokens.
- The only credential is the OAuth sign-in to your own Transcribe so account.

## Disconnect

Remove the plugin or connector in Grok, then revoke access under **Connected apps** in your Transcribe so [Settings](https://transcribe.so/settings/connected-apps).

## Privacy

Privacy policy: [transcribe.so/privacy-policy](https://transcribe.so/privacy-policy)

## Support

Email [support@transcribe.so](mailto:support@transcribe.so).

## License

MIT. Copyright (c) 2026 SUNMOON.CO PTE. LTD. See [LICENSE](LICENSE).
