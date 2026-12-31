# Blood Notch

Your Mac's notch, showing what your Claude Code sessions are doing. Allow or deny their requests without going back to Terminal, control the music or video that is playing, join the next meeting, and keep files on a shelf. It is a 3.6 MB download that uses almost no CPU while closed, written in [Blood](https://github.com/anomalyco/blood).

![A permission request in the notch, with Deny and Allow buttons](docs/request.png)

| | |
|---|---|
| ![Three sessions with their tokens](docs/agents.png) | ![A song playing](docs/music.png) |
| ![Today's meetings and a focus timer](docs/today.png) | ![Files, a folder, a link and text on the shelf](docs/shelf.png) |

## Install

**[Download Notch 0.1.4](https://github.com/shashwatjha17/blood-notch/releases/download/v0.1.4/Notch-0.1.4.dmg)** (3.6 MB), or see [all releases](https://github.com/shashwatjha17/blood-notch/releases).

This fork adds music and video from any app to the Music tab. The original project is [sanskarOH/blood-notch](https://github.com/sanskarOH/blood-notch).

You need a Mac with Apple silicon and macOS 15 or later. It has been run on macOS 26.4 and 27.2, on a Mac with a camera notch.

1. Download `Notch-0.1.4.dmg` from the link above, open it, and drag Notch to Applications.
2. Open Notch. macOS stops it the first time, because the app is not registered with Apple. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.
3. Hover over the notch and click **Connect**.

Each release has a `.sha256` file to check the download against. If you would rather not trust a download, build it yourself; it takes one command.

## Connect Claude Code

Connect saves a dated copy of `~/.claude/settings.json`, then adds one hook for each of eight events and leaves the rest of the file as it was. Sessions started after that show up. Terminal is the only terminal app whose tabs it can bring forward.

**To remove Notch,** click **Disconnect** in Settings, quit with the power button, and delete the app and the folder `~/.blood-notch`. If you delete the app without disconnecting, the hooks do nothing.

## What it does

- **Agents:** every session, what it was asked, how long it has been working and the tokens it has used. Click one to open its Terminal tab; right-click for more, including End session.
- **Requests:** the notch opens with the exact command or change. Allow or deny it there, or answer in Terminal as always.
- **Music:** what is playing in any app that shows in Control Center, such as Apple Music, Spotify, or a video in your browser, with play, pause, skip and seek, and a cassette when it has no cover. Spotify also has shuffle, repeat and volume.
- **Today:** the meetings left today with Join buttons, a focus timer and the battery. The notch opens two minutes before a meeting. Right-click a meeting to write to the organiser, open it in Calendar, or hide it here.
- **Shelf:** drag files, links, text or images onto the notch, and out again into any app: a chat, a web page, an editor. Your files are never moved or deleted.

Meetings come from the Calendar app, so a Google calendar shows up once its account is added there. Notch asks for the calendar only when you click "Show my meetings", and never changes it. macOS asks before the app may control Terminal and Spotify. Screen Recording is asked for only if you choose the colour that matches the window in use.

## Settings

The gear at the top right has eight fonts, eight colours (one follows the window you are using), four sizes each for the open panel and the closed notch, three animation styles, how long to hover before the notch opens, and switches for each tab, alerts, meeting reminders, token counts, the glass and opening at login.

![The Settings tab](docs/settings.png)

## Safety

- Nothing is approved without a click, and Allow ignores clicks for the first 0.6 seconds.
- If the app is closed, crashes or sends no clear answer, the helper prints nothing and Claude Code asks in Terminal as usual.
- Questions, plans and requests over 16,000 bytes can only be answered in Terminal.
- Events travel over a socket in `~/.blood-notch` that only your user can open. The one thing the app fetches is the current song's cover, from Spotify's own image host. Other apps hand their covers to macOS, and Notch reads them from there.
- Join opens only Google Meet, Zoom and Teams links.
- A web page can put any words on a drag, so text from a browser is never treated as the path of a file on your Mac.
- Dragging a file off the shelf always gives a copy or a link, so the original stays where it is.
- Token counts come from the logs Claude Code keeps on your Mac. Only the numbers are used, and nothing is sent anywhere.
- End session signals a process only if it is still your Claude Code on that session's terminal.
- For the window colours, macOS hands the app a 48 by 48 picture of the window in use when you switch, and about every ten seconds while you are active. One colour is kept; the picture is never saved.

## Benchmarks

Everything that moves is drawn at 120 frames a second on a 120 Hz screen: opening, closing, changing tabs, menus. In a simulated test, opening started about 55 ms after the event that asks for it.

Measured on 30 December 2026 on an Apple M5 with 24 GB, macOS 26.4. The 15 agents are simulated: real hook calls, no real Claude sessions.

| State | CPU, % of one core | Memory |
|---|---|---|
| Closed, nothing running | 0.03 | 26 MB |
| Closed, meeting countdown showing | 0.20 | 71 MB |
| Closed, 15 agents working | 0.15 | 27 MB |
| Closed, all 15 also running tools | 1.7 | 75 MB |
| Agents tab open, 4 working | 8.5 | |
| Music tab open | 0.25 | 85 MB |
| Today tab open, 12 meetings | 0.19 | 84 MB |
| Shelf tab open, 12 files | 0.35 | 84 MB |

| Hook calls | Median | Slowest |
|---|---|---|
| One at a time | 4.8 ms | |
| 15 agents at once, 55 calls, none failed | 21.5 ms | 24 ms |

The Agents tab was measured again after its marks went from 24 to 60 frames a second.

What the work on speed changed, before the Today and Shelf tabs were added:

| | Before | After |
|---|---|---|
| CPU, closed with agents working | 18% | 0.02% |
| CPU, Agents tab open with 15 agents | 10.6% | 3.0% |
| Screen drawing by macOS, agents working | 43% | 17% |
| Hook call | 41 ms | 4 ms |

These are single samples of 3 to 8 seconds, so small differences mean little. macOS's own screen drawing is not in the first table: it depends on whatever else is on screen, and moved between 7% and 25% during the run.

## Build it yourself

You need Apple's command line tools (`xcode-select --install`) and [Blood](https://github.com/anomalyco/blood) 0.0.26.

```sh
./build.sh
open build/Notch.app
```

To keep macOS permissions across rebuilds, create a code signing certificate called `Notch Local Signing` in Keychain Access; `build.sh` uses it when it is there. `./release.sh` tests, builds and packs the disk image.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), and [CLAUDE.md](CLAUDE.md) for the map of the code. Report security problems privately, as [SECURITY.md](SECURITY.md) says.

## Licence

[MIT](LICENSE). The fonts are under the SIL Open Font License, with each licence in `resources/fonts/`. They were cut down to Latin letters and resized: Hanken Grotesk (Classic), Fredoka (Bubble), Bricolage Grotesque (Quirky), Unbounded (Wide), Pixelify Sans (Pixel), Caveat (Handwritten), Geist Mono (Code) and a renamed version of Orbitron (Space).

This is an independent project. It is not made or endorsed by Anthropic, Apple or Spotify, whose names are used only to say what it works with.
