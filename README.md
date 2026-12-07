# Notetaker AI

Capture meeting audio, take notes, and review transcripts. Connect a calendar for scheduled meetings.

[Download for Mac](https://github.com/rocketshiphq/notetaker-ai/releases/latest) · [Mac entry point](Sources/NotetakerAI/main.swift) · [Windows companion](desktop-windows/) · [Browser app](web/)

## Build for Mac

Use macOS 15 or later and Xcode 26 or later.

```sh
git clone https://github.com/rocketshiphq/notetaker-ai.git
cd notetaker-ai
REEL_PRODUCT=notetaker ./scripts/build-app.sh
open "dist/Notetaker AI.app"
```

Run `swift test` from the repository root. See [self-hosting](docs/self-hosting.md) to configure online features with your own services.

## Source and releases

This repository publishes the desktop and web source for Notetaker AI. The two apps share a Swift package, browser components and service code, so these directories appear in both product repositories. This source snapshot is based on upstream revision `128af5742c13ed8e18b3ddd48a93b051c08153c0` with deployment configuration and test data prepared for public use. The [release notes](https://github.com/rocketshiphq/notetaker-ai/releases) identify the version of each Mac installer.

Report issues or submit source changes here. The companion product is available in [its own repository](https://github.com/rocketshiphq/recorder-ai).

## License

[MIT](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) for bundled components.
