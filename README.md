# Secure Keyboard — corresponding source for test-pr46

This repository holds corresponding source for Secure Keyboard releases (GNU GPL v3.0). This snapshot is tag `test-pr46` (test-pr46), published 2026-12-04.

Clone and build instructions: [BUILDING.md](BUILDING.md).
This source repo does not ship APKs.

A private Android keyboard. It works like the iOS keyboard, and nothing you type or say ever leaves your phone.

Based on [HeliBoard](https://github.com/HeliBorg/HeliBoard) (GPL-3.0), which is based on OpenBoard and AOSP LatinIME (Apache-2.0). Free software, GPL-3.0. See [NOTICE](NOTICE) for the other keyboards whose behavior this app follows.

## Setup

The English (US) dictionary is included in the app. After you enable Secure Keyboard, words are corrected. Nothing is downloaded.

To stop using that included list: open the keyboard's Settings, choose Dictionaries, tap English (United States), then "Don't use the included dictionary". The list is removed from this phone. Turning English off in Languages does the same. An update does not put the included list back.

To use a different list: on that same screen, add a dictionary file from this phone. A file you add is kept, and the included list is not written over it.

If the language you are typing has no dictionary, Settings says so: "This language has no dictionary, so words are not corrected." Open Languages, tap the language, and add a dictionary file from this phone.

The English word list is HeliBoard's experimental AOSP build (`main_en_us__experimental`), Creative Commons Attribution 4.0. HeliBoard, OpenBoard, and AOSP LatinIME are credited in [NOTICE](NOTICE).

## What it does

- **Learning autocorrect.** Fixes mistyped words, including neighbouring-key slips, and learns how you type. Everything it learns stays on the device and can be wiped in Settings > Text correction.
- **Swipe typing.** Slide across the letters to type a word. The decoder is our own open-source code, not a closed-source library.
- **Push-to-talk dictation.** Hold the mic and speak. Speech is turned into text on the phone by [whisper.cpp](https://github.com/ggml-org/whisper.cpp) running the OpenAI Whisper base.en model. No audio is sent anywhere.
- **iOS-style cursor control.** Drag on the space bar to move the cursor smoothly in any direction.
- **Emoji suggestions.** Type a word like "sun" and get the matching emoji.
- **WhatsApp/iOS-style layout.** One emoji key and a large send key.

## Privacy

- The app has **no INTERNET permission**. It cannot connect to anything. The build pipeline checks this on every release and fails if it ever changes.
- No analytics, ads, telemetry, crash reporting, accounts or cloud features.
- Microphone permission is used only while you hold the dictation button.
- Location permission is asked only when you tap Location. One fix is inserted as a maps link and is not stored. Background location is never used.
- Android backup is disabled.
- Full details: [PRIVACY_POLICY.md](PRIVACY_POLICY.md) and [securekeyboard-project/docs/PRIVACY.md](securekeyboard-project/docs/PRIVACY.md).

**Not yet independently audited.** The code is public so anyone can review it, but no outside security firm has examined it.

## Install

This repository is corresponding source. It does not include APKs. Build from source (see BUILDING.md) or install a build you already received.


## Build

```
git clone --recurse-submodules https://github.com/zenv99/SecureKeyboard-source
./gradlew :app:assembleRelease
```

Builds and checks run in GitHub Actions. See [securekeyboard-project/README.md](securekeyboard-project/README.md) for the development guide.

## License and credits

Secure Keyboard is licensed under the [GNU General Public License v3.0](LICENSE). It is a modified version of HeliBoard (copyright Helium314 and contributors), which is based on OpenBoard and the Android Open Source Keyboard. This is not the official HeliBoard. The original HeliBoard readme is kept in [docs/HELIBOARD_README.md](docs/HELIBOARD_README.md). A founder note is in [docs/ABOUT.md](docs/ABOUT.md).

Third-party components and their licenses are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
