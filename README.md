# Uzbek STT

Offline Uzbek speech-to-text Android app. Speak, and your words appear in the middle of the screen as you talk.

- Engine and model: [tinyasr](https://github.com/dkaraush/tinyasr) (`uz` model, trained with kotib.ai), running in the app as WebAssembly inside a WebView. No audio leaves the phone.
- The APK is built by GitHub Actions (`.github/workflows/build.yml`): it fetches the model and WASM engine from the tinyasr repo, bundles them as assets, builds a debug APK and publishes it under **Releases**.
- Scripts: Latin and Cyrillic (toggle at the top).

## License

tinyasr and its model files are GPL-3.0-or-later. This app bundles them and the page code follows the tinyasr web demo, so this repository is distributed under GPL-3.0-or-later as well. The original license text ships inside the APK as `LICENSE-tinyasr.txt`.
