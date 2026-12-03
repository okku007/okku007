<h1 align="center">hey, i'm moksh</h1>

<p align="center">
  i make native mac apps, real-time audio stuff, and Kotlin Multiplatform apps that run everywhere.<br>
  most of them exist because something bugged me and nobody had fixed it yet.<br>
  a lot of them are about music.
</p>

<p align="center">
  <a href="https://moksh.dev">moksh.dev</a> ·<br>
  <a href="https://www.linkedin.com/in/moksh-desai-981911211/">linkedin</a> ·<br>
  <a href="mailto:contact@moksh.dev">contact@moksh.dev</a>
</p>

---

### <img src="assets/icons/box.svg" width="20" height="20" align="top"> out in the world

**[Lockside](https://lockside.moksh.dev)** · macOS<br>
13 widgets for your mac lock screen: now playing with a seek bar, synced lyrics, weather, stocks, calendar, system monitor, news.<br>
they show up when you lock and disappear when you unlock. arrange them over your actual wallpaper in Layout Studio.<br>
beta out now · no analytics in the app.

**[SplitStream](https://splitstream.moksh.dev)** · [live on Google Play](https://play.google.com/store/apps/details?id=dev.moksh.splitstream)<br>
formula 1 on your home screen: seven widgets for race countdowns, standings, driver stats, lap records and trivia.<br>
one Kotlin Multiplatform core, native Compose on Android, SwiftUI + WidgetKit on iOS.

### <img src="assets/icons/headphones.svg" width="20" height="20" align="top"> audio stuff

**[Anchor](https://github.com/okku007/xm5-head-tracking-macos)**: head-tracked spatial audio for Sony WF-1000XM5 on a mac.<br>
macOS never reads the buds' head tracking, so i reverse-engineered the undocumented HID interface (25 Hz over Bluetooth), then run system audio through measured HRTFs so the sound stays put when you turn your head.

| | |
|---|---|
| [**fxsound-macos**](https://github.com/okku007/fxsound-macos) | FxSound's real-time EQ + effects ported to macOS. JUCE, universal binary, no locks or allocations on the audio thread |
| [**autocrate**](https://github.com/okku007/autocrate) | menu-bar app that picks what to play next in Apple Music by key + BPM, from on-device DSP. 96.4% key coverage over a 2,011-track library |
| [**sonic-signature**](https://github.com/okku007/sonic-signature) | reads your Last.fm taste and recommends in-ear monitors. one KMP codebase on Android, iOS, desktop and web, no backend |

### <img src="assets/icons/clock.svg" width="20" height="20" align="top"> in the works

**Auralis**: a mac music player for people with a DAC. instead of a "bit-perfect" switch, it shows what your DAC is actually being sent.

### <img src="assets/icons/pen.svg" width="20" height="20" align="top"> writing on [moksh.dev](https://moksh.dev)

- **the number was real. it measured the wrong thing.** building XM5 head tracking even though my own tooling said it wouldn't work
- **screenshare can't see this**: a Windows overlay that screen capture can't see
- **hugo, docker, nginx and systemd**: how moksh.dev deploys with one command

### <img src="assets/icons/flask.svg" width="20" height="20" align="top"> rabbit holes

- turning a file's raw bytes into **watercolour paintings**. the same file always gives the same painting, and no AI is involved
- [**zephyrus**](https://github.com/okku007/zephryus): manage Docker on your server from your phone over SSH
- moving my whole AI coding setup from one agent to another, and writing it down so any agent can pick it up

### <img src="assets/icons/terminal.svg" width="20" height="20" align="top"> what i reach for

**apple** `Swift` `SwiftUI` `AppKit` `SwiftPM` `GRDB`<br>
**multiplatform** `Kotlin` `KMP` `Compose` `Glance` `WidgetKit` `SQLDelight` `Ktor`<br>
**audio** `Core Audio` `JUCE` `C++` `IOKit HID` `real-time DSP`<br>
**everything else** `Python` `TypeScript` `FastAPI` `Docker` `Nginx` `GitHub Actions`

### <img src="assets/icons/sparkle.svg" width="20" height="20" align="top"> bonus facts

- i measure first and claim later. if a README of mine has a number in it, i ran the test
- i care about headphones, DACs and F1 more than is healthy
- B.Sc. CS at VNSGU, graduating 2027. shipping between classes
- based in Valsad, India

<p align="center"><sub>always building something · say hi</sub></p>
