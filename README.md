# Notetaker AI

Record a call and come back to what people decided, who took each action, and what remains open. Read the recap beside the original transcript in a workspace you can host.

[Download for Mac](https://github.com/rocketshiphq/notetaker-ai/releases/latest) · [Build for Windows](desktop-windows/PACKAGING.md) · [Self-host Notetaker](docs/self-hosting.md)

[![Deploy the web app with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Frocketshiphq%2Fnotetaker-ai&project-name=notetaker-ai&repository-name=notetaker-ai)

The deploy button publishes the web preview. Open `/notetaker` to try its browser recording link. For calendar sync, transcripts, and saved notes, connect the services in the [deployment guide](docs/web-deployment.md).

[What it does](#what-it-does) · [Platforms](#platforms) · [Privacy and access](#privacy-and-access) · [Costs](#costs) · [Get started](#get-started) · [Updates and source](#updates-and-source) · [Reference and license](#reference-and-license)

![Recent meeting notes in the configured Notetaker AI web workspace](docs/images/notetaker-ai.png)

*Example account and meeting titles.*

## What it does

### Choose which calls to record

Connect Google Calendar and select the calendars you want Notetaker to check. Choose per-meeting approval or confirm standing participant consent for eligible meetings. On a Mac, meeting capture defaults to audio only. You can also select Apple calendars, record an open call, or paste a Google Meet, Zoom, or Microsoft Teams link.

### Capture a scheduled call while your computer is asleep

With the cloud worker enabled, Notetaker can request admission to scheduled Google Meet and Teams calls. It saves the audio it receives. In a coordinated deployment, an available Mac can claim the meeting first. If the Mac is offline, the cloud participant can take the call. Meeting consent and host admission still apply. [Calendar and cloud capture](meeting-service/README.md#calendar-and-cloud-capture)

### Check decisions and action owners against the transcript

Each recap includes the outcome, topics, decisions, action items, and open questions. An action with an ambiguous owner is marked unconfirmed. When Meet or Teams provides live captions, the cloud worker can match speaker labels to transcript excerpts. Unmatched speech stays unattributed. On Mac, search by meeting title, switch between the summary and transcript, and copy either for follow-up.

### Find a conversation or ask across meetings

In the organization web library, filter past meetings by date, attendee, or **Shared with me**. Search across transcripts, or use **Search this note** inside a meeting. Ask a question about one call or across the notes you can access, then follow the cited meeting back to the source. Save recurring questions as personal prompts or share them with the team. An administrator must configure the delivery backend for these workspace features.

### Keep project notes and tasks together

Use a private folder to organize your own notes. For a project team, create a shared folder and add meetings to it. Its owner manages members and assigns view or edit access. The **Tasks** view collects action items across meetings so you can find open work and mark it complete. In an individual meeting, editors can revise the summary and add tasks. Copy the summary, transcript, or Markdown when you need the notes elsewhere.

### Use the notes from an AI assistant

The organization's **Connect an AI assistant** page issues a revocable connection key for a compatible MCP client. The connection is read-only and limited to meetings the signed-in user can open.

### Deliver the recap to the people on the invitation

The organization delivery service checks the calendar invitation, files the transcript in a private Notion data source, and emails a sign-in link to the organizer and eligible internal invitees. With Slack delivery enabled, matched internal recipients also get a private message with the outcome, action items, and notes link. A manual recording goes to its owner. Individual-account deployments keep notes in the owner's in-app library. [Organization delivery](delivery-service/README.md) · [Individual account setup](docs/public-signup.md)

## Platforms

| Where you use it | What you can do |
| --- | --- |
| [Mac](https://github.com/rocketshiphq/notetaker-ai/releases/latest) | Record an open call, join from the meeting workspace, connect calendars, and read notes or transcripts. |
| [Windows companion](desktop-windows/README.md) (experimental) | Join by link or calendar, including the default calendar in classic Outlook. Capture a window with computer audio and an optional microphone, transcribe locally or in the cloud, and choose whether to share the result. |
| [Web workspace](docs/web-deployment.md) | Sign in to a configured deployment, choose calendars and recording preferences, and open recent notes. The static preview includes a link to the browser recorder. |
| [Cloud worker](meeting-bot/README.md) | Capture audio from supported scheduled Meet and Teams calls while desktop clients are offline. |

## Privacy and access

Organization recap links require sign-in. Notes initially go to verified recipients. Authorized users can invite colleagues to view or edit, add notes to shared folders, or allow colleagues with a company link to read the summary. Speaker names help readers follow a transcript. Calendar identities determine who receives it. In public signup mode, a verified Google account grants calendar access individually and owns its private notes.

On Windows, saved recordings stay on the computer until you choose to share them. **Share recording** creates a video link anyone holding it can open. **Share video and transcript** includes the transcript in that viewer. Cloud transcription sends audio for processing. [Windows sharing](desktop-windows/README.md) · [Self-hosting and private storage](docs/self-hosting.md)

## Costs

The MIT-licensed software has no per-seat fee. Local capture uses your computer and disk. For hosted notes, budget for the services you enable.

| Feature | What contributes to the bill |
| --- | --- |
| Hosted workspace and private library | Web hosting, Firebase authentication, database operations, file storage, and downloads. |
| Unattended recording | Worker runtime, task queues, and stored meeting audio. Longer calls use more runtime and storage. |
| Cloud transcription and summaries | Audio sent to the configured transcription model and text processed by the summary model. |
| Organization delivery | Your email provider and private Notion workspace. |

## Get started

### Record your first meeting on Mac

1. Download the Mac installer above and open Notetaker AI. Start a test call with a consenting participant.
2. Choose **Record an open call**. Grant the requested microphone and system-audio permissions, then stop capture when the call ends.
3. Open the saved call in the workspace. Where transcription and summaries are available, switch between the transcript and summary to check what was captured.

### Host a meeting workspace

1. For a web preview, use **Deploy to Vercel** above with the repository root as the project root. Open `/notetaker`. The [web deployment guide](docs/web-deployment.md) also covers setup with a coding assistant and Lovable.
2. For private notes, pick the setup for [individual Google accounts](docs/public-signup.md) or [a Google Workspace organization](docs/self-hosting.md). Configure your Firebase project, authorized web origin, and meeting backend. Add the worker for unattended calls and the delivery service for organization recaps.
3. Sign in, save a calendar selection and consent preference, then run a test call. Open the resulting notes as an intended recipient and verify that another account cannot read them.

### Build for Mac

Use macOS 15 or later and Xcode 26 or later.

```sh
git clone https://github.com/rocketshiphq/notetaker-ai.git
cd notetaker-ai
REEL_PRODUCT=notetaker ./scripts/build-app.sh
open "dist/Notetaker AI.app"
```

Run `swift test` from the repository root. See the [Mac entry point](Sources/NotetakerAI/main.swift), [web client](web/), [Windows companion](desktop-windows/), and [browser extension](browser-extension/).

## Updates and source

Download Mac installers and checksums from [Notetaker AI releases](https://github.com/rocketshiphq/notetaker-ai/releases). Mac builds configured with an update feed offer **Check for Updates…**. Windows administrators can distribute signed updates through their own [App Installer feed](desktop-windows/PACKAGING.md). To update a self-hosted web workspace, deploy your updated fork with its [organization configuration](docs/organization-configuration.md).

Notetaker AI and [Recorder AI](https://github.com/rocketshiphq/recorder-ai) share desktop, browser, and service code. This desktop and web snapshot is based on upstream revision `128af5742c13ed8e18b3ddd48a93b051c08153c0`. Use the [issue tracker](https://github.com/rocketshiphq/notetaker-ai/issues) for bugs and feature requests.

## Reference and license

[Organization configuration](docs/organization-configuration.md) · [Meeting API](meeting-service/README.md) · [Cloud capture](meeting-bot/README.md) · [Recap delivery](delivery-service/README.md)

[MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
