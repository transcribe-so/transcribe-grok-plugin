# Changelog

## 1.10.0 (2026-12-14)

- New skill `translate-video`: translates the speech in an X video post, YouTube video or podcast, line by line with timestamps and speaker labels, or as bilingual subtitles. Checks the translation allowance before a job starts.
- New skill `summarize-video`: chapters with timestamps first, then key takeaways; show notes, and an X thread or YouTube chapters ready to paste.
- New skill `who-said-what`: answers what was said from the recording and checks whether a quote was really said (said it, said something close, or not found in this recording), with a captioned clip as a follow-up.
- `transcribe-audio`: leads with X video posts; new X links section (accepted links, photo posts, mirror hosts, quoted posts, linked YouTube videos, short links, Spaces and broadcasts not supported yet, text-only posts); reuses an existing transcription of the same link; the wait is about 45 seconds per call.
- `get-transcript`: now for recordings already transcribed; X threads via `getTranscriptionTimestamps`; times are linked only when the source has deep links (X and TikTok sources show plain `[mm:ss]`); the wait is about 45 seconds per call.
- Skills carry `argument-hint` and `metadata.short-description`.
- Manifests: version 1.10.0, description names X video posts and translations, Cursor keywords made specific.
- README: X and Grok usage, all five skills, example prompts per skill, reworded billing section.
