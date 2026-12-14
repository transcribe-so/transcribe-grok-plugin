# Transcribe so plugin for Grok

Find who said what and exactly when in an X video post, YouTube video, podcast or recording, directly from Grok.

This plugin connects Grok to [Transcribe so](https://transcribe.so) through its hosted MCP server. Paste the link to an X post with a video, a YouTube video, a podcast episode or a media file, and Grok gets a transcript with speaker labels and timestamps, a summary with chapters, a translation into another language, or the exact moment a quote was said. It can also make subtitle files and short captioned clips.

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

   then run **Developer: Reload Window** and open **Customize** to check that it loaded. Once you install it from the marketplace, delete that folder so the plugin does not load twice.
2. Follow the sign-in prompt for the **transcribe-so** server and approve the access.

### Grok Bot

1. Open **Connect apps** from the sidebar, search for **Transcribe so** and add it. Until the marketplace listing is live, in the desktop app choose **Add a custom connector** at the bottom of **Connect apps**, enter the name `Transcribe so`, pick **Remote HTTPS**, enter the **Server URL** `https://transcribe.so/mcp` (leave **Client ID** empty) and choose **Add plugin**. You can also ask your Bot to add the MCP server `https://transcribe.so/mcp`.
2. Choose **Authenticate** on the app, or **Connect** on the card in the chat, then sign in to Transcribe so and approve the access. The app then shows under **Installed**.

### Grok on grok.com

1. Go to [grok.com/connectors](https://grok.com/connectors), click **New Connector**, then select **Custom**.
2. Enter `https://transcribe.so/mcp`, sign in to Transcribe so and approve the access.

## Sign-in

Sign-in uses OAuth in your browser. You sign in to your own Transcribe so account, or create one on the same page. There is no API key to paste, and the plugin stores no credentials.

## Use it with X posts

1. On the post with the video, choose **Share**, then **Copy link**.
2. Paste the link into a Grok chat together with your request, for example "translate this video into English".

Tagging Grok Bot under a post with a video does not start a task ([Grok docs](https://docs.grok.com/grok-bot/tag-on-x)), so paste the link into the chat instead. X Spaces and live broadcasts are not supported yet; if you have a direct link to the recording file, use that link instead.

## Skills

| Skill | What it does |
|---|---|
| `translate-video` | Translates what is said in a video or podcast, line by line with timestamps, or as bilingual subtitles (the original line plus the translation) |
| `summarize-video` | Key takeaways with timestamps, chapters, show notes, and an X thread or YouTube chapters ready to paste |
| `who-said-what` | Answers "what did they say" from the recording, and checks whether a quote was really said, with the speaker and the time |
| `transcribe-audio` | Transcribes an X video post, YouTube video, podcast, platform page, direct media link or local file, with a quote first |
| `get-transcript` | Reads a recording already transcribed: the full transcript, chapters, quotes with timestamps, subtitles, clips and cited answers |

In the Grok Build terminal UI and Agents Window, each skill also runs as `/skill-name`.

## Try it

After sign-in, paste a link with one of these requests. Before a job starts, the skills check the length and amount with `getQuote`, which starts nothing and charges nothing.

**Translate** (`translate-video`)

- "Translate this video into English: https://x.com/user/status/123"
- "What are they saying in Italian here? Translate it verbatim with timestamps."
- "Traduce el vídeo al español: https://www.youtube.com/watch?v=..."
- "Are these subtitles accurate? Give me English subtitles as an SRT file."

The skill transcribes the speech, translates it, and answers with a one-line gist, then the translation line by line with times and speaker labels. Subtitle files hold the original line with the translation under it.

**Summarize** (`summarize-video`)

- "Summarize this video, key takeaways: https://x.com/user/status/123"
- "Give me the chapters and timestamps of this podcast episode: https://..."
- "このポッドキャストを要約して、チャプターも付けて: https://www.youtube.com/watch?v=..."
- "Make an X thread of the main points."

The answer leads with 3-5 takeaways, each with its time, then the chapter list. An X thread or YouTube description chapters come ready to paste.

**Who said what** (`who-said-what`)

- "What did she say about interest rates in this interview? https://www.youtube.com/watch?v=..."
- "Did he really say 'we will never raise taxes'? https://x.com/user/status/123"
- "At what minute does he talk about the merger?"

The skill searches the transcript for the exact words and answers with one of three: said it (the words, the speaker and the time, with the lines around it), said something close (the real words and how they differ), or not found in this recording (and what was searched). It can then make a captioned clip of that moment.

**Transcribe and read** (`transcribe-audio`, `get-transcript`)

- "Transcribe this video word for word with speakers: https://x.com/user/status/123"
- "Full transcript of this podcast episode: https://..."
- "Give me YouTube subtitles for my last transcription."

Times link to the moment when the source supports it, for example YouTube, Vimeo and SoundCloud. X and TikTok videos have no links to a moment, so times show as plain `[mm:ss]`.

## Billing

- A quote (`getQuote`, `getClipQuote`) starts nothing and charges nothing.
- The paid tools are `transcribe`, `retryTranscription` and `renderClip`. They use the hours included in your Transcribe so plan, or your account balance.
- Before a paid job, Grok shows you the quote and waits for your go-ahead unless you already gave it a limit.
- Every paid call takes a `max_charge_usd` ceiling. If the real figure is higher, the server refuses the call and nothing is started.
- Translations use the translation allowance of your plan, and questions answered with `askTranscription` use the daily Q&A allowance.
- Plans are listed on [transcribe.so](https://transcribe.so/).

## Network endpoints and permissions

- The plugin declares one remote MCP server, `https://transcribe.so/mcp` (streamable HTTP, OAuth). The terminal UI reads it from `.grok-plugin/plugin.json` and `.mcp.json`; the Agents Window and Grok Bot read it from `.cursor-plugin/plugin.json` and `mcp.json`. Both files name the same server. It runs no local process.
- It has no hooks and no commands, and it reads no environment variables or tokens.
- Local files: only when you ask Grok to transcribe a file on your computer, the `transcribe-audio` skill calls `createUpload` and sends that one file by HTTP PUT to the URL it returns, on Transcribe so's file storage (a presigned upload URL). Nothing else on your computer is read or sent.
- The only credential is the OAuth sign-in to your own Transcribe so account.

## Disconnect

Remove the plugin or connector in Grok, then revoke access under **Connected apps** in your Transcribe so [Settings](https://transcribe.so/settings/connected-apps).

## Privacy

Privacy policy: [transcribe.so/privacy-policy](https://transcribe.so/privacy-policy)

## Support

Email [support@transcribe.so](mailto:support@transcribe.so).

## License

MIT. Copyright (c) 2026 SUNMOON.CO PTE. LTD. See [LICENSE](LICENSE).
