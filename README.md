# Notetaker AI

Record a meeting window on your Mac. With a configured Reel deployment, get transcripts and summaries, connect Google Calendar, or have the Reel bot join an eligible Google Meet or Microsoft Teams call.

[Download for Mac](https://github.com/rocketshiphq/notetaker-ai/releases/latest) · [Self-hosting guide](https://github.com/rocketshiphq/reel-open/blob/notetaker-v1.2.31/docs/self-hosting.md) · [Open-source code](https://github.com/rocketshiphq/reel-open)

## Install and use

Download [the Mac installer](https://github.com/rocketshiphq/notetaker-ai/releases/latest), open the disk image, and drag **Reel Notetaker** to Applications. It supports Apple silicon and Intel Macs running macOS 15 or later.

Open Reel Notetaker from Applications and choose a meeting window. For transcripts, summaries, calendar joining, and cloud capture, follow the self-hosting guide. On a configured web deployment, open Notetaker to work with meetings. Bot capture requires participant consent and may require host admission.

## Build from source

The Mac build needs Xcode 26 or later.

```sh
git clone https://github.com/rocketshiphq/reel-open.git
cd reel-open
git checkout 9e8f55c3b90b5556b845da4c32041d612f5f1fb4
REEL_PRODUCT=notetaker ./scripts/build-app.sh
```

[Source for the current installer](https://github.com/rocketshiphq/reel-open/tree/9e8f55c3b90b5556b845da4c32041d612f5f1fb4)

## Updates and feedback

Use **Watch → Custom → Releases** on this repo to follow Notetaker AI updates. Report product bugs or request features in [Issues](https://github.com/rocketshiphq/notetaker-ai/issues). Send code contributions to the [shared Reel source repo](https://github.com/rocketshiphq/reel-open) so both apps benefit from fixes.

Looking for [Recorder AI](https://github.com/rocketshiphq/recorder-ai)?

The Reel source is available under the [MIT License](https://github.com/rocketshiphq/reel-open/blob/main/LICENSE).
