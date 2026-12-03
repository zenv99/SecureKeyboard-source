# Building Secure Keyboard 1.0.23

This tree is the complete corresponding source for Secure Keyboard `1.0.23`
(tag `test-1.0.23` in https://github.com/zenv99/SecureKeyboard-source). It is published under the GNU GPL v3.0
so users of the shipped APK can study, modify, and rebuild the program.

Official signing keys are not included. A rebuild is unsigned or signed with
your own key, and will not install as an update over an official build.

## Get this source

```sh
git clone https://github.com/zenv99/SecureKeyboard-source SecureKeyboard-source
cd SecureKeyboard-source
git checkout test-1.0.23
```

Or download the source zip attached to the GitHub Release for tag `test-1.0.23`.

- whisper.cpp is vendored under `third_party/whisper.cpp` at upstream commit `d1be6fde11ac6e0407606b4e42fe72d34add8037`.

## Requirements

- JDK 17
- Android SDK and NDK (this tree records `ndkVersion` in `asr/build.gradle.kts` when the ASR module is present)
- Android Gradle Plugin as pinned in the Gradle files
- The Gradle wrapper in this tree (`./gradlew`)

## Build

```sh
./gradlew :app:assembleRelease
```

See `README.md` and, if present, `securekeyboard-project/README.md` for more development notes.

## License

See `LICENSE` (GPL-3.0), `NOTICE`, and `THIRD_PARTY_NOTICES.md`.
