# Sagt.ai

**Swedish speech-to-text that runs on your own machine.**

Sagt.ai is a Windows and macOS app that transcribes Swedish meetings using
[KB-Whisper](https://huggingface.co/KBLab/kb-whisper-small), the speech model
trained by KBLab at the National Library of Sweden on 50 000+ hours of Swedish
speech.

The free tier runs the model **locally**. Audio never leaves the device, it works
offline, and it needs no account.

## Why a desktop app rather than a bot

Sagt.ai listens to the computer's own audio — microphone *and* system audio — so
it captures meetings in Teams, Zoom, Skype and Meet **without a bot joining the
call**, and without needing the meeting organiser's permission. It also captures
what no meeting-platform integration can: a phone call on speaker, a conversation
in a room, a recording being played back.

## Repositories

| | |
|---|---|
| [**sagt-desktop**](https://github.com/sagt-ai/sagt-desktop) | The desktop client for Windows and macOS. MIT licensed. |

The desktop source is public so the privacy claims can be read rather than taken
on trust — if we say audio stays on your machine, you can check.

## Links

- **[sagt.ai](https://sagt.ai)** — product, pricing, downloads
- **[Try it on Hugging Face](https://huggingface.co/spaces/sagt-ai/kb-whisper-demo)** —
  transcribe a Swedish clip with KB-Whisper in the browser
- **[Data processing agreement](https://sagt.ai/personuppgiftsbitradesavtal)** and
  **[subprocessor list](https://sagt.ai/underbitraden)** — published, dated, with
  30 days' notice on changes
- **[Guides](https://sagt.ai/sv/resurser)** — how to transcribe Swedish audio,
  what Teams and Zoom can and cannot do, and where your audio actually goes

## Known limitations

Windows and macOS on Apple Silicon — no Intel Mac build, no Linux build.
The interface is in Swedish.
Local transcription is Swedish only — the paid tier routes other languages to the cloud.
Export to Word, Markdown and plain text is part of Pro; free users copy transcripts to the clipboard.
There is no PDF export.

---

Built by **EDI Labs AB** · Org.nr 556972-4171 · Stockholm, Sweden
[hej@sagt.ai](mailto:hej@sagt.ai)
