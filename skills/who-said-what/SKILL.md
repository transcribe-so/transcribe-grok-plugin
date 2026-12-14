---
name: who-said-what
description: "Find what someone said and when in an X video post, YouTube video or podcast, and check whether a quote was really said. Use for 'what did he say', 'what is she saying about this', 'did he really say that', 'at what minute does she talk about it', or checking a quote against the full recording. Also for '¿qué dijo?' and '何と言った'."
argument-hint: "<video link> [question or quote]"
metadata:
  short-description: "What was said, by whom and when, and quote checks"
---

# Who said what, and when

Answer from the recording itself: transcribe it with the `transcribe-so` MCP
server, then quote the exact words with the speaker label and the time.

## When to use

- "What did he say?", "what is she saying here?", "what did they say about
  rates?" (a question about the content).
- "Did he really say 'X'?", "is this quote real?", "at what minute does she
  say it?" (checking a quote).
- In any language ("¿qué dijo?", "何と言った").

## What you need

- A link to the full recording: an X post with a video, a YouTube video, a
  podcast episode or another public recording. This skill answers only
  from the recording; without a link, ask for one.
- The question or the quote.
- The Transcribe so tools. If `getQuote` and `transcribe` are not available,
  the server is not connected: tell the user how to connect and stop.
  - Grok Bot: Connect apps, choose Transcribe so, Authenticate, sign in.
  - Grok Build terminal UI: `/mcps`, select transcribe-so, press `i`.
  - Grok Build Agents Window: Customize, transcribe-so, sign in.
  - grok.com: grok.com/connectors, the Transcribe so connector, sign in.

X links: use `x.com/<user>/status/<id>` (also `/i/status/<id>`) with
`source: "platform_url"`. Rewrite `fxtwitter.com`, `vxtwitter.com`,
`fixupx.com` and `xcancel.com` to `x.com`. A video in a quoted post: use the
quoted post's link. A post that links a YouTube video: use the YouTube URL
with `source: "youtube"`. Expand a `t.co` link if you can, else ask for the
post link. Spaces, broadcasts and live streams are not supported yet: say so.
Offer to work from a direct link to the recording file, or from a local file
where you can upload it from a shell (the `transcribe-audio` skill);
otherwise point to https://transcribe.so/transcriptions.

## Steps

1. Reuse: call `listTranscriptions` and compare the source URLs with the
   link. `completed`: skip to step 4. Still running: go to step 3 with its
   id. Anything else (for example `quoted` or `failed`): continue with step 2.
2. Call `getQuote` (pass `language` when the user names the spoken
   language). When `retail_usd` is 0 or within a limit the user gave,
   go ahead; otherwise tell the user the amount and wait. Then `transcribe`
   with `max_charge_usd` set to the agreed figure and an `idempotency_key`.
   On `max_charge_exceeded`, report the figure and ask; never raise the
   ceiling yourself. If the call times out, check `listTranscriptions` before
   retrying (full retry rules: the `transcribe-audio` skill).
3. Call `waitForTranscription` (about 45 seconds per call; `_timed_out: true`
   means call again). After about 5 calls, give the dashboard link
   https://transcribe.so/transcriptions/<id> and say an email arrives when it
   is done.
4. A question about the content:
   - Read cached answers first: `getTranscriptionResult` with
     `include: ["qna"]` (uses no allowance).
   - Otherwise call `askTranscription` (`id`, `question`). Each answer uses
     the daily Q&A allowance; `no_answer: true` uses nothing.
5. Checking a quote:
   - `searchSegments` with `transcription_ids: [id]` is a case-insensitive
     substring search in the language that was spoken. Try 2-3 short,
     distinctive phrases from the quote in that language, since speech and a
     quote rarely match word for word.
   - No hit: call `askTranscription` with the claim before saying it is not
     there; its `citations[]` show the closest real words.
   - Read 1-2 lines of context around a hit with `getTranscript`
     (`format: "md"`, timestamps on) near that time. If the hit lies past
     the inline `content` (`truncated: true`), give the hit line alone.

## Errors

- Link refusals (`unsupported_url`, `link_refused`, `login_required`,
  `youtube_members_only`): relay the message and ask for a public link.
- A length refusal (`duration_minutes`, `cap_minutes`) or another refusal
  with `retry: false`: relay `error.message`. When it also says
  `saved: true`, the job was kept: once the user finishes it, call
  `waitForTranscription` with its `transcription_id`; never transcribe again.

## Check the result

- Quote only words that a tool returned. Never paraphrase inside quote marks.
- `speaker` null means unknown: never attribute that line. Never attach a
  real person's name to a speaker label unless `speaker_name` is set.
- A finding covers this recording only.

## What to return

The answer first, in 1-3 sentences. For a quote check, one of three:

- **Said it:** "exact words" (Speaker 2, 12:34), plus the line before and
  after.
- **Said something close:** the actual words from the `askTranscription`
  citation, and how they differ from the quote.
- **Not found in this recording:** say which phrases you searched. Never
  conclude it was never said beyond this recording.

Link a time to `url` or `segment_url` only when it is non-null; x.com and
TikTok sources have no deep links, so write a plain `[mm:ss]`. End with
https://transcribe.so/transcriptions/<id>. If the user wants to reply on X,
give paste-ready text; never post for them.

Offer a captioned clip of the moment: `getClipQuote` (`transcription_id`,
`start_seconds`, `end_seconds`), tell the user `charge_usd` and wait, then
`renderClip` with `max_charge_usd` and an `idempotency_key`, then `getClip`
with `wait_seconds`. Use `output: "video"` with `rights_affirmed: true` only
when the user confirms they own the video or may reuse it; otherwise the
audiogram (the default).

## What needs the user's OK

- `transcribe` when `retail_usd` is above 0 and above any limit the user gave.
- `renderClip` when `charge_usd` is above 0 and above any limit the user gave.
- `output: "video"` (the user's word that they may reuse the video).
- Raising `max_charge_usd` after `max_charge_exceeded`.
