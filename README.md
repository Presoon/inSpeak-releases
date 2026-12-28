# inSpeak

Voice dictation and call transcription for Windows. Hold a shortcut, speak, then release it to insert the text into your active application.

[Download the latest installer](https://github.com/Presoon/inSpeak-releases/releases/latest) · [All releases](https://github.com/Presoon/inSpeak-releases/releases) · [Website](https://inspeak.pro)

## Getting started

1. Download `InSpeak-Setup-<version>.exe` from Releases and run it.
2. Follow three short steps: choose your language and microphone, download the speech model (about 660 MB) and try a test dictation.
3. Click a text field in the application you want to use. Hold **Ctrl + Win**, speak, then release the keys to insert your dictation.

Requires **Windows 11 or Windows 10 version 2004 or later, x64**, a microphone, and internet access for the initial model download. You can choose a different keyboard or mouse shortcut in settings.

## What it does

- Recognizes speech locally in 25 European languages, including Polish and English, with automatic language detection and punctuation.
- Shows a floating widget with recording levels, your words while you speak and processing status.
- Transcribes Teams, Discord and browser calls: click **REC** on the widget. Your microphone is "Me", the sound of other apps is "Others". With an optional download (about 121 MB) it tells the others apart as "Person 1", "Person 2" and so on. Save the transcript as a TXT file when you stop.
- Keeps a searchable local history so you can copy or correct earlier dictations.
- Writes names, acronyms and project terms your way with your own dictionary, and suggests words from your corrections.
- Supports push-to-talk and hands-free shortcuts.

Speech recognition works offline after the model download. Recordings, history and dictionary stay on your PC. Call audio is not saved.

## Optional AI editing

AI editing is **off by default**. To use it, enable it in settings and add your own OpenAI API key. Enabling AI means consenting to send text to OpenAI; microphone recordings are not sent.

The widget offers three actions for the text you select, or for the whole field when nothing is selected. In Word, Outlook and Excel, select the text first.

- **Correct** fixes punctuation, capitalization and obvious recognition errors while preserving the meaning.
- **Translate** translates into the language selected in settings. It can also have its own shortcut.
- **Prompt** turns your text into a clearer prompt for AI.

These actions replace the text with the result and do not press Enter. A separate option, **AI summary**, sends a call transcript to OpenAI when you save it and adds a short summary on top. AI features require internet access and use **separate OpenAI API billing**, which is not included in a ChatGPT subscription. Some applications do not expose a compatible editable field.

## Updating

inSpeak updates itself. You can turn automatic updates off in settings and install newer versions from Releases. Updates retain your settings, history, dictionary and downloaded speech model.

This repository contains the project description and compiled application releases.
