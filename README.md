# HiDock Hub

Turns recordings from your HiDock into a transcript, a summary, decisions and actions. It runs on your own computer, picks up new recordings by itself, and works with mixed Arabic and English.

This is an independent app. It is not made or endorsed by HiDock.

## Download

| | |
|---|---|
| **Windows 10 or 11** | [Get the latest installer](https://github.com/omar67/hidock-hub/releases/latest) (`HiDock-Hub-Setup-….exe`) |
| **Mac with Apple silicon** | [Get the latest DMG](https://github.com/omar67/hidock-hub/releases/latest) (`HiDock-Hub-…-arm64.dmg`) |

On Windows it installs only for you and needs no administrator.

The app isn't signed yet, so your computer may warn you the first time:

- **Windows:** choose **More info**, then **Run anyway**.
- **Mac:** drag the app to Applications and open it. When macOS blocks it, go to **System Settings > Privacy & Security** and choose **Open Anyway**.

On a computer managed by your company, ask IT first and don't work around a block.

## Set up

1. Plug the HiDock straight into the computer. The app shows when it finds it.
2. Add an [ElevenLabs](https://elevenlabs.io) key for the transcript and an [OpenAI](https://platform.openai.com) key for the notes. You can choose other services, or a model on your own computer.
3. Record for 30 seconds and stop. The notes appear in the Inbox.

![Setup](images/setup.png)

![Inbox](images/inbox.png)

## Good to know

- **Updates:** Windows installs new versions by itself. On the Mac, the app tells you when there is one to download.
- **Your data:** recordings, notes and settings stay on your computer, and your keys are kept in the system's password store. The app never deletes anything on the HiDock.
- **What is sent out:** audio goes to the transcription service you choose, and the transcript to the service that writes the notes. Tell people when you record them, and only record what you are allowed to.
- **Tested with** the HiDock H1.

Licenses of code this app builds on are in [NOTICES.txt](NOTICES.txt).
