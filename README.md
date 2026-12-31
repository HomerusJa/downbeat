# Downbeat

A minimal tempo timer for strength training, built as a tiny web app (PWA). Enter a tempo like `3:1:2:0`, choose reps, sets and rest, and Downbeat counts you through every phase with colors and beeps.

## Tempo format

Four numbers in seconds: `down : hold : up : hold`.

`3:1:2:0` means 3 s lowering, 1 s hold at the bottom, 2 s lifting, no hold at the top. Phases with 0 seconds are skipped.

Each number has its own box. Ways to fill them in:

- Type `3120`: each digit jumps to the next box.
- Type `3:1:2:0`: any separator works (`:`, `,`, `.`, `-`, space), and so do Enter and Tab. Use one for phases of 10 seconds or more, e.g. `10:0:1:0`. On a phone's number pad, that's the comma or period key.
- Paste a tempo into any box to fill all four.

## Features

- Large, color-coded countdown for each phase, with a different beep pitch per phase
- A double beep at the start of every rep, plus a rep and set counter
- Automatic rest between sets with a 5-second countdown (a beep every second)
- Adjustable start delay ("Start in", default 5 s, 0 to start right away) and rest time (hidden when there is only one set)
- **Pause** and **Skip** during rests: the first Skip jumps to 5 seconds left, the next one starts the set
- Beeps play along with your music, with nothing to set up, and a mute button on every screen
- Four color themes (tap the theme row on the setup screen): Signal, Ink, Duo, Mono
- Keeps the screen awake while a workout runs
- Installable and works offline after the first visit
- No accounts, no tracking, no network requests. Settings are stored on your device only

## Use it

Open the hosted page [`https://homerusja.github.io/downbeat/`](https://homerusja.github.io/downbeat/).

- **iPhone:** Safari → Share → Add to Home Screen
- **Android:** Chrome → ⋮ → Install app / Add to Home screen

## Tweaking

Everything lives in `app/index.html`: `COUNTDOWN` (seconds of countdown beeps and the Skip target), `THEMES` plus the CSS color variables, and `FREQS` (beep pitch per phase).

## Known limitations

- Browsers suspend pages when the phone locks, so keep the screen on during a workout.
- Web apps can't vibrate on iOS, so cues are visual and audio only.
- On iPhone, a web app can't keep your music playing *and* beep through the speaker in silent mode. Downbeat keeps the music, so turn silent mode off or use headphones. Web apps can't detect either one, so the app can't warn you.
- iOS can cut the sound when you switch apps, get a call or lock the phone. Downbeat tries to recover on return; if it stays quiet, tap anywhere on the screen.
- Developed and used on an iPhone. Android and desktop browsers should work but haven't been tested.

## License

MIT, see [LICENSE](LICENSE).

## How this app was made (with AI)

The first version of Downbeat was built in a single conversation with **Claude** (Anthropic's AI assistant, Claude Sonnet 5.5) in the Claude mobile app, in December 2026. I described what I wanted and tested every version on my phone. Claude wrote all the code and generated the icon (a short Python/Pillow script). I have kept developing it with Claude since then.

How it went:

1. **Choosing the basis.** I asked whether a website or an iOS app was best. Claude recommended a web app because it needs no Mac, Xcode or Apple developer account.
2. **First version.** A single `index.html` with a tempo parser, phase countdown, beeps and a rep counter. I asked for the design to be as minimal as possible.
3. **Colors.** I didn't like the first palette, so Claude added four themes I could switch between on my phone to compare. They are still in the app.
4. **Controls.** I asked for a way to skip and pause the rest. Testing showed the Skip button was visible during reps, where it did nothing. That was a bug: Claude's own CSS overrode the `hidden` attribute. Rep counters in the breaks were hidden too.
5. **Sound.** I reported that the Ready countdown sounded wrong. Claude audited the logic and fixed several problems: beeps only on the last 3 of 5 seconds, quieter beeps than the phase cues, a missed first beep on short breaks, and a one-frame display glitch.
6. **Sharing.** I wanted to share it with Android users, so Claude added the manifest, service worker and icons.
7. **Name.** Claude proposed a few names and I picked Downbeat.

What that means in practice: the ideas, requirements and decisions are mine, the implementation is the AI's. The code has no automated tests and was checked only by using it. This is fine as this is intended first and foremost as a personal application, and the app's scope is manageable.
