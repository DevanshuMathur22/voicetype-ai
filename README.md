# VoiceType AI

VoiceType is a Tauri desktop app for dictating into the focused text field in browsers and other desktop apps. Its global shortcut is `Command+Space` on macOS and `Control+Alt+Space` on Windows and Linux.

## Run it

For the already-built Apple Silicon Mac app, open `VoiceType AI.app` in this folder.

The app stays in the menu bar after its window is closed. Use the menu bar icon to reopen it or quit.

To run the development version from a terminal:

```sh
npm install
npm run tauri dev
```

The first run needs an internet connection to download the roughly 150 MB Whisper base model. After that, offline speech recognition runs on-device. No paid AI service is required.

## Dictate

1. Open VoiceType and download the offline model from the dashboard.
2. Grant microphone permission when prompted. On macOS, also allow VoiceType under **System Settings → Privacy & Security → Accessibility** so it can type into other apps.
3. In the app or browser where you want text, focus its text field.
4. Press `Command+Space` on macOS or `Control+Alt+Space` on Windows and Linux, then speak. VoiceType types each completed phrase after a short pause; press the shortcut again to stop while that field is still focused.

Use the shortcut for cross-app dictation. Clicking **Start dictation** brings the VoiceType window forward, so speech started that way has no destination in another app until you focus its text field. macOS may reserve `Command+Space` for Spotlight; if VoiceType reports that the shortcut is unavailable, reassign Spotlight’s shortcut and reopen VoiceType. Cross-app typing also requires VoiceType AI to be enabled under **System Settings → Privacy & Security → Accessibility**.

Audio is held in memory during the session and is not saved to a recording file. The shortcut works while VoiceType is running.

## Online word correction

Online mode still uses the local Whisper model for speech recognition. It sends only the recognized text (never microphone audio) to Google's Gemini API for conservative word/spelling correction. Create a free API key in Google AI Studio and add it in Settings. The Gemini free tier has usage limits and may change; Google states that free-tier content may be used to improve its products. The key is stored in the app configuration file on this computer. Do not use this mode for confidential or sensitive dictation. If correction fails, VoiceType types the original Whisper transcript instead.

## Current limits

- VoiceType types phrase-sized chunks after short pauses rather than streaming individual words.
- Whisper supplies recognition and punctuation. A separate grammar-rewrite layer is not connected yet; Hindi-English mixed speech correction needs additional work.
- Online mode does not provide cloud speech recognition: Whisper still transcribes locally, and Gemini only corrects recognized text.
- Cross-app typing relies on OS input permissions and must be exercised in real target apps on both macOS and Windows before release.
- The current Mac app is ad-hoc signed and has not been notarized. The DMG installer could not be created in this environment; the `.app` bundle was produced successfully.

## Build

```sh
npm run lint
npm run build
cd src-tauri && cargo check
```

For a desktop installer, use `npm run tauri build` on a machine with the platform's Tauri prerequisites installed. Windows builds and permissions still need verification on Windows.
