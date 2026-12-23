<div align="center">

<img src="icon.png" width="64" height="64" alt="Voice Helper for Claude">

# Voice Helper for Claude

**Control Claude with your voice — no keyboard, no mouse.**
Say the wake name («Claude», or «Клод» in Russian), dictate your request — the helper starts dictation, sends the message and turns the microphone off by itself.

[![Latest version](https://img.shields.io/github/v/release/vladkharitonov87/claude-voice-helper-releases?label=version&color=D97757)](https://github.com/vladkharitonov87/claude-voice-helper-releases/releases/latest)
[![Release date](https://img.shields.io/github/release-date/vladkharitonov87/claude-voice-helper-releases?label=released)](https://github.com/vladkharitonov87/claude-voice-helper-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/vladkharitonov87/claude-voice-helper-releases/total?label=downloads)](https://github.com/vladkharitonov87/claude-voice-helper-releases/releases)
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)

<br>

[![Download for Windows](https://img.shields.io/badge/Download_for_Windows-D97757?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/vladkharitonov87/claude-voice-helper-releases/releases/latest)

<sub>The <code>voice-helper-for-claude-&lt;version&gt;-setup.exe</code> file in the <b>Assets</b> section ·
<a href="https://github.com/vladkharitonov87/claude-voice-helper-releases/releases">Release history</a> ·
<a href="https://voice-helper-for-claude.com">Website</a></sub>

</div>

---

> [!NOTE]
> The voice commands work in **English** and in **Russian**. Choose the dictation language in
> **Settings → General → Dictation language** (Russian by default): the wake name, the command words
> and the speech model follow it. The app's interface is available in **English** (the default) and
> **Russian** — choose it in **Settings → General → Language**; below, the names of its menu items
> and settings are given in both languages.

## What it does

- 🎙️ **Listens for the wake name.** Say «Claude» (in Russian — «Клод») and Claude starts recording — your hands stay free.
- 📨 **Sends by itself.** The message goes out after a short pause, or right away on the «send» command.
- ↩️ **Cancels and stops.** «cancel» clears the input field, «stop» interrupts Claude's reply.
- 🔇 **Turns Claude's microphone off** after every command, so Claude does not hear anything extra.
- 🔒 **Recognizes commands on your computer**, offline: no audio is sent anywhere.
- 🧭 **Moves around Claude.** A new chat, choosing a folder, switching to a session, showing the limits of your account and opening Claude's settings — all by voice (see the table below).
- 💬 **Understands your own words** (optional). «Claude, start a new session», «show my limits», «go to the folder …» — download the speech model once in the settings and say commands the way you like; the exact words keep working without it. If a request is not a command, the helper shows what it heard and does nothing.
- 🎯 **Learns not to react to look-alike words.** Words that sound like the name («cloud», «холод») are picked automatically as exceptions, and you can add a word to them straight from the tray menu after a false start. The «Check the word» button shows what the app hears when you say a word.
- ⏸️ **Pauses on a hotkey.** Pause and resume listening from the tray menu or with a hotkey (Ctrl + Alt + V by default; a key, a combination, or the middle/side mouse button — set in the settings).
- 🟢 **Shows its state** with the tray icon: listening, recording, no microphone, paused.
- ⚙️ **Configured in the app:** dictation language, command words, delays, microphone, sounds, hotkeys, light or dark theme, interface language (English or Russian).
- 🛡️ **Explains itself** if Claude is running as administrator and offers to restart the helper with the same rights, and if Claude's interface is not in English (see Requirements).
- 🔄 **Updates itself:** the tray menu tells you about a new version — one click and it is installed, with a progress window.

## Voice commands

The words below are the defaults of each dictation language; all of them can be changed in the settings.

| Say in English | Say in Russian | What happens |
|---|---|---|
| **«Claude»** (and a pause) or **«Claude, dictate»** | **«Клод»** (and a pause) or **«Клод, записывай»** | Claude starts dictation — the text appears in the input field |
| *dictate your text and stay silent for 1.5 s* | *диктуйте и помолчите 1,5 с* | The message is sent automatically |
| **«Claude, send»** | **«Клод, отправь»** | Send right away, without waiting for the pause |
| **«Claude, cancel»** | **«Клод, отмена»** | Discard what you dictated |
| **«Claude, stop»** | **«Клод, стоп»** | Stop the reply Claude is writing right now |
| **«Claude, new chat»** | **«Клод, новый чат»** | Start a new chat in the Claude window |
| **«Claude, choose folder»** and a folder name | **«Клод, выбор папки»** and a folder name | On the new session screen, pick the folder you named from Claude's folder list; if none sounds like it, you get a notice and can choose by hand |
| **«Claude, switch to session»** and a few words of a title | **«Клод, переключись на сессию»** and a few words of a title | In the Claude sidebar, switch to the session whose title sounds like the words you said; if several fit, the topmost one is chosen, if none fits, nothing happens |
| **«Claude, limits»** | **«Клод, лимиты»** | Opens Claude's own limits card (the plan, the session and weekly usage, when they reset) in the Claude window you were in last (the installed Claude and a portable copy can be different accounts) and closes it by itself after a few seconds, 5 by default; the delay is set in the voice commands settings. Works from any app, as long as a Claude window has had the focus since the helper started. If Claude runs as administrator, the helper offers to restart itself with the same rights |
| **«Claude, close limits»** | **«Клод, закрой лимиты»** | Closes the limits card right away |
| **«Claude, open settings»**, **«Claude, close settings»** | **«Клод, открой настройки»**, **«Клод, закрой настройки»** | Opens and closes the settings of the Claude app |

**In your own words.** In **Settings → Voice commands**, download the speech model (242 MB, once) and turn on
**Say commands in your own words**. Then say the name and the request in one go: «Claude, create a new chat»,
«Claude, switch to the session release notes». Every word has to make sense for the command, so «Claude, fix the settings
page» runs nothing. «send» and «cancel» are always exact words. The model works offline and takes about 360 MB of memory
while it is on.

While recording, «send» and «cancel» also work without the name. Starting a recording, stopping
a reply, a new chat, choosing a folder, switching a session and opening or closing Claude's settings work only when the Claude window is active, so a random phrase in a conversation will not
trigger anything in the background. All words and delays can be changed in the settings, **Voice commands**
(«Голосовые команды») section.

## Installation

1. Click **Download for Windows** above and download
   `voice-helper-for-claude-<version>-setup.exe` from the **Assets** section.
2. Run the installer and allow the changes — the app is installed for all users into
   `C:\Program Files\Voice Helper for Claude`. Shortcuts on the desktop and in the Start menu are optional checkboxes in the installer.
3. If Windows shows "Windows protected your PC", click **More info → Run anyway**. The installer is
   not digitally signed yet, so SmartScreen does not recognize it.
4. In Claude, choose the same dictation language as in the helper: **Settings → General → Voice → Language**
   (English or Russian). The helper's own setting is **Settings → General → Dictation language**.

After the installation the helper appears in the tray and starts with Windows (you can turn this off in
the settings). Click the icon to open the settings.

> [!TIP]
> You can check that the file was downloaded intact by its SHA-256 checksum, which is shown next to the
> file on the release page:
> `Get-FileHash .\voice-helper-for-claude-<version>-setup.exe`

## Requirements

| | |
|---|---|
| System | Windows 10 or 11, 64-bit |
| Claude | The Claude desktop app for Windows with voice input, its interface language set to English (the helper does not work with Claude in another language: it shows a notice and ignores the commands) |
| Microphone | Any: built-in, headset or USB — chosen in the settings |
| Command language | English or Russian — chosen in the settings (Russian by default) |
| Interface language | English or Russian — chosen in the settings |

There is nothing else to install: speech recognition and everything else needed are included in the installer. Only the optional
model for commands in your own words is downloaded separately, from the settings.

## Updating

The app checks for new versions by itself — every 6 hours and on **Check for updates**
(«Проверить обновления») in the tray menu. When a new version is out, the menu shows **Update to X.Y.Z**
(«Обновить до X.Y.Z»): the helper downloads it, verifies its checksum, installs it and restarts itself. You can also update
manually by installing the new version over the old one. Your settings are kept.

What changed in each version is in the [release history](https://github.com/vladkharitonov87/claude-voice-helper-releases/releases).

## Privacy

- Commands are recognized locally ([Vosk](https://alphacephei.com/vosk/) and, for commands in your own words, [GigaAM](https://huggingface.co/ai-babai/gigaam-v4-onnx)) — audio never leaves your computer and is not saved.
- The text itself is dictated by Claude's built-in voice input — the helper presses its buttons and, when you say «send», briefly reads the input field to drop that word.
- The only internet access is the update check and the download of the update from GitHub, and, only when you press **Download** in the settings, one download of the speech model from Hugging Face. No accounts, no telemetry.
- The log is stored on your computer only and does not contain the dictated text; it lists the commands, the last words heard when a «stop» is rejected and, for the folder and session commands, the words you said and the names found.
- Requests that were not understood can be kept in a separate text file, `%LocalAppData%\ClaudeVoiceHelper\refused-phrases.txt`, to see which words are missing. Folder and session commands said without a name and phrases in which the assistant's name was not made out go there too. This is off until you turn it on in **Settings → Voice commands**; the file has no sound and no dictated text, never leaves your computer and is limited to 256 KB.

## Uninstalling

**Windows Settings → Apps → Installed apps → Voice Helper for Claude → Uninstall.**
Your settings stay in `%AppData%\ClaudeVoiceHelper` — delete that folder if you no longer need them.

## Questions and bugs

Found a bug or have an idea? [Create an issue](https://github.com/vladkharitonov87/claude-voice-helper-releases/issues).
Please attach the version (tray icon menu) and the log from `%AppData%\ClaudeVoiceHelper\logs`.

---

<sub>Voice Helper for Claude is an independent project not affiliated with Anthropic. Claude is a trademark of Anthropic, PBC.</sub>
