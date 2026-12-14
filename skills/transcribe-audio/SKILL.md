---
name: transcribe-audio
description: "Transcribe an X video post, YouTube video, podcast or other recording word for word, with speaker labels and timestamps. Also takes Apple Podcasts, SoundCloud, Vimeo, Twitch, Loom, public TikTok and Facebook video posts, a direct file link or a local file, and adds chapters, sections and cited Q&A. Use when the user wants a transcript or same-language subtitles of a recording not transcribed yet."
argument-hint: "<link to an X post, YouTube video, podcast or file>"
metadata:
  short-description: "Transcribe a video or podcast link with speakers and timestamps"
---

# Transcribe audio or video

The bundled `transcribe-so` MCP server turns recordings into speaker-labelled,
timestamped transcripts with automatic chapters, sections, and cited Q&A.

## When to use

The user wants a recording transcribed: "transcribe this video", "full
transcript", "word for word", "who is speaking", for a recording that is not
in their Transcribe so library yet. Summaries and chapters are the
`summarize-video` skill; reading a recording that is already transcribed is
the `get-transcript` skill.

## Sources

- `youtube`: a YouTube video URL
- `platform_url`: a public page URL on a supported platform (Apple Podcasts,
  SoundCloud, Vimeo, Twitch, Loom and similar, plus public TikTok, X and
  Facebook video posts)
- `external_url`: a direct http(s) link to an audio or video file
- `upload`: a local file (shell agents only): call `createUpload` for a
  presigned PUT URL (15 minute TTL), PUT the bytes, then pass the returned
  `upload_id` together with `duration_seconds`. Without a shell, point the
  user to https://transcribe.so/transcriptions to add the file there.

## X links

- Accepted with `source: "platform_url"`: `x.com/<user>/status/<id>`
  (optionally ending in `/video/<n>`), `x.com/i/status/<id>` and
  `x.com/i/web/status/<id>`, also on `twitter.com`, `mobile.x.com` and
  `mobile.twitter.com`.
- A link ending in `/photo/<n>` is refused as a photo post: ask for the post
  link without that ending, or for the video post.
- Links on `fxtwitter.com`, `vxtwitter.com`, `fixupx.com` or `xcancel.com`:
  rewrite the host to `x.com` and keep the path.
- The video sits in a quoted post: use the quoted post's own link.
- The post only links a YouTube video: use that YouTube URL with
  `source: "youtube"`.
- A `t.co/...` short link: expand it first if you can follow redirects;
  otherwise ask the user for the post link.
- X Spaces (`x.com/i/spaces/...`), broadcasts (`/i/broadcasts/...`) and live
  streams are not supported yet. Say so in one line, and offer to transcribe
  it from a direct link to the recording file, or from a local file where you
  can upload it from a shell (the `upload` source below). Never claim a Space
  was transcribed.
- A text-only post has nothing to transcribe: say so.
- `error.reason` `unsupported_url`, `link_refused` or `login_required`: relay
  the message and ask for a link to a single public post with a video (a
  protected post cannot be read).

## Steps

1. Reuse first: call `listTranscriptions` and compare each source URL with
   the link. `completed`: read it with the `get-transcript` skill. Still
   running: wait on its id (step 4). Anything else (for example `quoted` or
   `failed`): continue with step 2. Do not transcribe the same link twice.
2. Preview before creating a job: call `getQuote` first. It starts nothing;
   it returns the length, the detected title and what the job would use from
   the user's existing Transcribe so account (`retail_usd`, 0 when the account
   already includes it). When `retail_usd` is 0, or within a limit the user
   already gave, go ahead; otherwise tell the user the figure and wait for a
   go-ahead. Pass the figure the user agreed to as `max_charge_usd` to
   `transcribe`; the server enforces it: if the real figure is higher the call
   is refused with `max_charge_exceeded` and nothing is started. Report the
   refused figure and ask; do not raise the ceiling yourself. When the user
   names the spoken language, pass it as `language` (to `getQuote` and
   `transcribe`); `getQuote` refuses a language that is not supported before
   anything is charged.
3. Call `transcribe` with the source. It returns `id` immediately; jobs are
   asynchronous. When the recording names people, products or brands that
   speech recognition tends to misspell, pass `vocabulary`: up to 50
   `{term, heard_as}` entries, each with 1-5 wrong spellings that the
   transcript replaces with the term (for example
   `{"term": "Postiz", "heard_as": ["Postie's", "Posties", "Postis"]}`). Use it
   for names and domain terms, never everyday words. Matching is whole-word and
   ignores case; a `heard_as` equal to its term is refused, and Chinese
   recordings are not corrected yet. A term shaped like a domain (`name.so`,
   `name.ai`) also matches its spoken form `name dot so` without listing it,
   and for `.so` the capitalized `Name So` / `Named So`; still list any other
   misspelling you expect. The terms apply to this job only and are fixed
   when it is created.
4. Wait with `waitForTranscription`: each call holds about 45 seconds;
   `_timed_out: true` means still processing, so call it again (this is the
   expected loop, not an error). After about 5 calls, give the user the
   dashboard link (https://transcribe.so/transcriptions/<id>) and say an email
   arrives when it is done; they can ask again later.
5. Retries: pass `idempotency_key`; without one `transcribe` is not idempotent
   (check `listTranscriptions` before retrying a timed-out call). Keep the
   SAME key unless one of the NEW-key cases below applies:
   - SAME key: a retry with the same arguments replays the first result.
     After `queue_full` or a server error (neither is stored under the key),
     wait `retry_after` seconds first. If reading the source took longer than
     45 seconds, retry the same key once; if that is refused the same way,
     stop and tell the user (for `external_url`, pass `duration_seconds` if
     you know the length). On `not_ready` saying the earlier call is already
     in flight, it is still running and the server ends its preview within
     45 seconds: keep retrying the same key. A `not_ready` saying the earlier
     request just completed with an error recorded nothing: retry, same key.
   - `not_ready` with `stale: true` (no result recorded after 120 seconds):
     check `listTranscriptions` for the `client_reference` you sent. A job
     there in ANY status counts as found, so do not create another; if it is
     still `quoted` (not started yet), tell the user. Only if none is listed
     use a new key. If you sent no `client_reference`, do not switch keys on
     your own: tell the user.
   - NEW key: refusals are replayed under the key for 24 hours too, so a new
     key is needed only after a refusal you actually received that says
     nothing was started, once its cause is fixed (for example
     `insufficient_funds` or `max_charge_exceeded` after the user resolved
     it, or a corrected input), or in the `stale` case above. Changed
     arguments after such a refusal are a new request and take the new key.
   - Key rejected because the arguments differ, and you never got an answer
     to the first call: it may have gone through. Re-send the SAME key with
     the original arguments to get that result back, or check
     `listTranscriptions` / `getTranscription`, before transcribing again;
     never switch keys just to get past that rejection.

Agents with their own public endpoint can pass `callback_url` to `transcribe`
to receive a signed `transcription.completed` / `transcription.failed`
webhook instead of polling (the per-job HMAC secret comes back as
`callback.secret`).

## What to return

Once the job is completed, read it with the `get-transcript` skill: the
answer first, then the transcript or quotes as "exact words" (Speaker 2,
12:34). Link a time to `url` only when it is non-null; x.com and TikTok
sources have no deep links, so write a plain `[mm:ss]`. End with the
dashboard link https://transcribe.so/transcriptions/<id>. If the user wants
to post the result on X, give paste-ready text; never post for them.

## What needs the user's OK

- `transcribe` when the quoted `retail_usd` is above 0 and above any limit
  the user gave.
- A higher `max_charge_usd` after `max_charge_exceeded`.

## Connecting

The tools above come from the hosted Transcribe so MCP server. The user signs
in to it once in the browser (OAuth); new users can create a Transcribe so
account on the same page.

If no Transcribe so tools (`getQuote`, `transcribe`) are available in this
conversation, the server is not connected yet. Do not guess or invent results. Tell the user how to connect,
then continue once they have:

- Grok Build terminal UI: run `/mcps`, select transcribe-so and press `i`,
  then sign in in the browser window that opens.
- Grok Build Agents Window: open Customize, find the transcribe-so server and
  follow its sign-in prompt.
- Grok Bot: open Connect apps, choose Transcribe so, then Authenticate (or
  Connect on the in-chat card) and sign in.
- Grok on grok.com: open grok.com/connectors, choose the Transcribe so
  connector and sign in.
- Any other app: open its connector or MCP server settings, choose
  transcribe.so, and sign in.

## Related

- Retrieve results, subtitles, clips, Q&A: see the `get-transcript` skill
- Translate, summarize or check a quote: the `translate-video`,
  `summarize-video` and `who-said-what` skills
- REST equivalent of everything here: https://transcribe.so/api/v1/openapi.yaml
- Developer docs: https://transcribe.so/developers/docs
