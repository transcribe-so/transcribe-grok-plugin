---
name: translate-video
description: "Translate the speech in an X video post, YouTube video or podcast into another language, line by line with timestamps. Use when the user asks to translate a video, wants what is said in it in another language, wants subtitles in another language, or asks whether a video's subtitles are accurate. Also for 'traduce el vídeo' and '動画を翻訳して'."
argument-hint: "<video link> [target language]"
metadata:
  short-description: "Translate what is said in a video, with timestamps"
---

# Translate a video

Transcribe the speech with the `transcribe-so` MCP server, then translate the
transcript, so the translation follows what is said (not the captions burned
into the picture).

## When to use

"Translate this video", "what are they saying, in English", "translate
verbatim", "give me English subtitles", "are these subtitles accurate", in any
language ("traduce el vídeo al español", "動画を日本語に翻訳して").

## What you need

- A link: an X post with a video, a YouTube video, a podcast episode or
  another public recording, or a direct file link.
- The target language (ask if it is unclear; default to the language the
  user writes in).
- The spoken language, if the user names it.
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
otherwise point to https://transcribe.so/transcriptions. A text-only post has nothing to
translate.

## Steps

1. Reuse: call `listTranscriptions` and compare the source URLs with the
   link. `completed`: skip to step 6. Still running: go to step 5 with its
   id. Anything else (for example `quoted` or `failed`): continue with step 2.
2. Call `getQuote` with the source. Pass `language` when the user named the
   spoken language; `getQuote` refuses a language we do not support before
   anything is charged. If `detected_language` is present and equals the
   target language, tell the user before transcribing that the speech looks
   to be in that language already, and offer the transcript (or
   same-language subtitles) instead; go ahead if the user says otherwise.
3. Before any charge, call `getTranslationQuota` with the quoted
   `transcription_id`. If `entitled` is false, `paused` is true, or
   `this_transcript_minutes` does not fit the day or month minutes left,
   tell the user before transcribing. If that call is refused for the quoted
   row, say translation is checked after transcription and ask whether to go
   ahead.
4. Quote gate: when `retail_usd` is 0 or within a limit the user gave, go
   ahead; otherwise tell the user the amount and wait. Call `transcribe` with
   the same source and `language`, `max_charge_usd` set to the agreed figure and an `idempotency_key`. On
   `max_charge_exceeded`, report the figure and ask; never raise the ceiling
   yourself. If the call times out, check `listTranscriptions` before
   retrying (full retry rules: the `transcribe-audio` skill).
5. Call `waitForTranscription` (about 45 seconds per call; `_timed_out: true`
   means call again). After about 5 calls, give the dashboard link
   https://transcribe.so/transcriptions/<id> and say an email arrives when it
   is done; the user can ask again later.
6. Call `requestTranslation` with `transcription_id` and `target_language`
   (for example "en", "es", "ja", "zh" or "zh-hant").
7. Call `listTranslations` until that language shows `completed`, at most
   about 6 times; `getTranslation` can be read while it fills. If it is
   still not `completed`, give what `getTranslation` has so far, say it is
   partial and still running, and give the dashboard link; never present it
   as the full translation. `failed`: say so.
8. Read `getTranslation` page by page (`after` = the previous `next_after`).
   Pair each `segment_index` with the segments from `getTranscriptionResult`
   (`include: ["segments"]`, with `segments_offset` / `segments_limit` for
   long recordings) for its time and speaker.
9. Subtitles: `getSubtitles` with `translation_languages: ["<code>"]` gives
   BILINGUAL cues (the original line, then the translation). Say so when you
   hand over the file. It is refused with `mode: "word"`,
   `format: "vtt-karaoke"` or `source: "materialized"`.

## Errors

- `same_language` (`invalid_request`): the speech is already in that
  language: give the transcript instead, or plain subtitles from
  `getSubtitles` if they asked for subtitles.
- `unsupported_language`: say we do not support that language; never guess
  a translation.
- `translation_not_in_plan`, or `translation_quota_exceeded` with
  `error.scope` `transcript` or `too_long`: permanent for this recording;
  never say "try later".
- `translation_quota_exceeded` with scope `day` or `month`, or
  `translation_unavailable`: relay the `retry_after`.
- Link refusals (`unsupported_url`, `link_refused`, `login_required`,
  `youtube_members_only`): relay the message and ask for a public link.
- A length refusal (`duration_minutes`, `cap_minutes`) or another refusal
  with `retry: false`: relay `error.message`. When it also says
  `saved: true`, the job was kept: once the user finishes it, call
  `waitForTranscription` with its `transcription_id`; never transcribe again.

## Check the result

- Every translated line has a matching segment; a missing one shows in
  `missing_segments`: say the translation is partial.
- The source language in `listTranslations` is what was spoken.

## What to return

1. One-line gist: the translated summary from the first page's `metadata`
   when present, else your own one line.
2. The translation line by line: `[mm:ss] Speaker 1: translated text`. Use
   a plain `[mm:ss]`; link a time only where a tool returned a non-null
   `url` for it (x.com and TikTok sources have none).
3. Cap around 60 lines. Past that, give the gist, the dashboard link and
   offer the subtitle file.
4. Offer subtitles (SRT) and end with
   https://transcribe.so/transcriptions/<id>.

Never attach a real person's name to a speaker label unless `speaker_name` is
set; `speaker` null means unknown. If the user wants to post it on X, give
paste-ready text; never post for them.

"Are these subtitles accurate": compare the subtitle text the user gives or
describes with the transcript and translation, and list each difference with
its time.

## What needs the user's OK

- `transcribe` when `retail_usd` is above 0 and above any limit the user gave.
- Going ahead when translation could not be checked before transcription.
- Raising `max_charge_usd` after `max_charge_exceeded`.
