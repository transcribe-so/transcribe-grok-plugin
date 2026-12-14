---
name: summarize-video
description: "Summarize an X video post, YouTube video or podcast: chapters with timestamps, key takeaways and show notes. Use for 'summarize this video', 'what are the main points', 'give me the chapters and timestamps', show notes, an X thread of the main points, and long interviews or podcasts. Also for 'resume este video' and '動画を要約して'."
argument-hint: "<video or podcast link>"
metadata:
  short-description: "Chapters and key takeaways of a video or podcast"
---

# Summarize a video or podcast

Transcribe the recording with the `transcribe-so` MCP server and answer from
its chapters, sections and acts, each tied to a time in the recording.

## When to use

"Summarize this video", "key takeaways", "what are the main points", "give
me the chapters with timestamps", "show notes for this episode", "make an X
thread of the main points", "YouTube chapters for my description", in any
language ("resume este video", "動画を要約して").

## What you need

- A link: an X post with a video, a YouTube video, a podcast episode or
  another public recording, or a direct file link.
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
summarize.

## Steps

1. Reuse: call `listTranscriptions` and compare the source URLs with the
   link. `completed`: skip to step 5. Still running: go to step 4 with its
   id. Anything else (for example `quoted` or `failed`): continue with step 2.
2. Call `getQuote` (pass `language` when the user names the spoken
   language). When `retail_usd` is 0 or within a limit the user gave,
   go ahead; otherwise tell the user the length and amount and wait.
3. Call `transcribe` with `max_charge_usd` set to the agreed figure and an
   `idempotency_key`. On `max_charge_exceeded`, report the figure and ask;
   never raise the ceiling yourself. If the call times out, check
   `listTranscriptions` before retrying (full retry rules: the
   `transcribe-audio` skill).
4. Call `waitForTranscription` (about 45 seconds per call; `_timed_out: true`
   means call again). After about 5 calls, give the dashboard link
   https://transcribe.so/transcriptions/<id> and say an email arrives when it
   is done; the user can come back to the same chat and ask again.
5. Call `getTranscriptionResult` (default `include`: chapters, sections,
   qna). For show notes add `acts` (3-15 long-form summaries).
6. Paste-ready output comes from `getTranscriptionTimestamps`; never
   assemble timestamp text yourself:
   - X thread: `format: "x"`. `variant: "quoted_sections"` returns
     `thread[]`, one post per item; `variant: "highlights"` returns the posts
     in `text`, separated by `---`. Use `thread[]` when present, else `text`.
   - YouTube description chapters: `format: "youtube"`.
   - Podcast apps: `format: "spotify"` or `"apple_podcasts"`.
   - On `not_ready` with `reason: "artifact_missing"`, call
     `regeneratePostingChapters` once, then try again.

## Errors

- `youtube_members_only`, `youtube_not_yet_available`, `share_not_public`,
  `link_refused`, `login_required`: relay the message and stop.
- A length refusal with `duration_minutes` and `cap_minutes`: the recording
  is longer than the account allows in one file. Relay `error.message`. When
  it also says `saved: true`, the job was kept: once the user finishes it,
  call `waitForTranscription` with its `transcription_id`; never transcribe
  again.
- `insufficient_funds`: relay the message; nothing was started.

## Check the result

- Every takeaway comes from a chapter, section or act of this recording; do
  not add facts that are not in it.
- Speaker labels are recording-local. Never attach a real person's name to a
  label unless `speaker_name` is set.

## What to return

Chapters come first. When the user asked a specific question about the
content (for example "does she mention the launch date?"), answer it in one
sentence before the chapters; a request for the main points is not such a
question.

1. The chapter list: `[mm:ss] Chapter title`. Link the time to the
   chapter's `url` only when it is non-null; x.com and TikTok sources have no
   deep links, so write a plain `[mm:ss]`. Leave out sections with
   `is_ad: true` (sponsor reads) unless the user asks about ads.
2. Takeaways: 3-5 bullets, each with its time, linked by the same rule.
3. Offer: an X thread of the main points, YouTube chapters, the full
   transcript, or a translation (the `translate-video` skill).
4. End with https://transcribe.so/transcriptions/<id>.

If the user wants to post on X, give `thread[]` (or `text`) as paste-ready
text; never post for them.

## What needs the user's OK

- `transcribe` when `retail_usd` is above 0 and above any limit the user gave.
- Raising `max_charge_usd` after `max_charge_exceeded`.
