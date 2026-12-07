# Notetaker AI

Turn a meeting into a transcript and a set of notes. Review recent meetings, decisions, and action items in a workspace your organization can host.

[Download for Mac](https://github.com/rocketshiphq/notetaker-ai/releases/latest) · [Windows build instructions](desktop-windows/PACKAGING.md) · [Self-host the full app](docs/self-hosting.md)

[![Deploy the web app with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Frocketshiphq%2Fnotetaker-ai&project-name=notetaker-ai&repository-name=notetaker-ai)

Open **/notetaker** on your deployment to see the meeting workspace. Sign-in, calendars, transcription, and saved notes require the services in the self-hosting guide. [Vercel setup and Lovable options](docs/web-deployment.md)

![Recent meeting notes in the configured Notetaker AI web workspace](docs/images/notetaker-ai.png)

*The account and meeting titles shown are examples.*

## Try your first meeting

1. Install the Mac app and grant microphone and system-audio access when prompted. For a first test, use a meeting you control.
2. Start audio notes for the call. For scheduled meetings, a configured calendar and meeting service can handle discovery and joining.
3. With transcription and delivery configured, open the completed meeting to review its notes and transcript.

## Build for Mac

Use macOS 15 or later and Xcode 26 or later.

```sh
git clone https://github.com/rocketshiphq/notetaker-ai.git
cd notetaker-ai
REEL_PRODUCT=notetaker ./scripts/build-app.sh
open "dist/Notetaker AI.app"
```

Run `swift test` from the repository root. See the [Mac entry point](Sources/NotetakerAI/main.swift), [web client](web/), [Windows companion](desktop-windows/), and [browser extension](browser-extension/).

## Source and releases

Notetaker AI and its [companion app](https://github.com/rocketshiphq/recorder-ai) share a Swift package, browser components, and services. Each repository includes those dependencies so it can be built on its own. This desktop and web snapshot is based on upstream revision `128af5742c13ed8e18b3ddd48a93b051c08153c0`. The [Mac releases](https://github.com/rocketshiphq/notetaker-ai/releases) have their own version history.

[Report an issue](https://github.com/rocketshiphq/notetaker-ai/issues) or submit a pull request here. The project is [MIT licensed](LICENSE). Bundled dependencies have their own [third-party notices](THIRD_PARTY_NOTICES.md).
