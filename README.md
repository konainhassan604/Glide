# Glide

**Talk to your Windows PC and it does the work.** Say "open Gmail and read my latest mail" and Glide opens the app, clicks, types and scrolls for you, then tells you what it did. It understands English, Urdu and Hindi.

Glide uses your own Claude plan (Pro or Max) through Claude Code. You do not need an API key.

> Glide is an independent project. It is not made by Anthropic.

## Download

- **[GlideSetup.exe](https://github.com/konainhassan604/Glide/releases/latest/download/GlideSetup.exe)**: Glide, with all features.
- **[GlideLiteSetup.exe](https://github.com/konainhassan604/Glide-lite/releases/latest/download/GlideLiteSetup.exe)**: [Glide Lite](https://github.com/konainhassan604/Glide-lite), a simpler version with fewer settings.

## What you need

- Windows 10 or 11
- A Claude Pro or Max plan
- [Claude Code](https://code.claude.com/docs/en/setup) (free, from Anthropic)
- Google Chrome
- A microphone and internet

## Install

1. Run the installer and choose **Yes**. If Windows says it does not know the publisher, choose **More info**, then **Run anyway**.
2. Glide opens as a small bar at the top of the screen. Sign in with your own Claude account if it asks.
3. Press **Talk** and speak.

## How to use

- Press **Talk** once, then keep talking. You do not press it for each request.
- Say **"stop"** or press **Esc twice** to stop it. Moving the mouse also stops it.
- **Ctrl+Alt+Space** works like the Talk button from any app.
- The arrow on the bar opens the chat and the settings. You can also type a request there.
- The bar hides at the edge of the screen when idle. Move the mouse there to bring it back. Drag it by the dots to move it.

## Quick commands

These work at once, without Claude, in English, Urdu or Hindi:

- **Volume:** "volume up", "volume down", "mute"
- **Screenshot:** "take a screenshot" (saved in Pictures\Screenshots)
- **Lock:** "lock the screen"
- **Reminders and timers:** "remind me in 10 minutes to call Ali", "set a timer for 5 minutes", "cancel reminders"
- **Open and close:** "open YouTube", "close Notepad" (closing asks first)

## More

- **Routines:** in Settings, give a list of requests a name, such as "Morning". Say "Morning" and it does them in turn.
- **Call it by name:** switch it on in Settings and the microphone stays on. Say "Noor, open YouTube", or just "Noor" and then the request. No need to press Talk. Press Talk to turn the microphone off. It rests while the PC is locked.
- **History:** the History tab lists your requests and its answers. Search it, do a request again, copy it or delete it. You can clear it or switch it off.
- **Start with Windows** and **check for updates** are switches in Settings. An update downloads from GitHub and is checked before it runs.
- **Problem report:** Settings > Make a problem report saves a text file in your Downloads folder that you can send. It has no conversations and no sign-in.

## Safety and privacy

Glide controls your real mouse and keyboard.

- It asks before it sends, deletes, buys, installs or changes account settings.
- It never types passwords, card numbers or one-time codes. It cannot use terminals or administrator prompts.
- A screenshot of your screen is sent to Claude (Anthropic) with each request. Close private things first.
- Live voice sends your speech to Google through Chrome. With Call it by name on, it sends what it hears all the time. Private voice stays on your PC but is slower.
- Chats are deleted from your PC when you press New chat or quit. The History tab keeps only the words of your requests and answers, on this PC, until you clear it.
- Checking for updates asks GitHub for the newest version once a day. Nothing about you is sent.
- Glide never reads or stores your Claude login. Claude Code handles the sign-in.

Each person must use their own Claude account. Anthropic's terms do not allow other products to offer Claude sign-in or to run on their users' Claude plans. If you want to sell Glide or offer it as a service, ask Anthropic first.

## Build from source

Python 3.13 on Windows:

    pip install mcp mss pillow comtypes faster-whisper sounddevice "sherpa-onnx<2" pycaw psutil pywebview pyinstaller pytest
    python app.py
    python -m pytest tests/test_app.py tests/test_safety.py
    python build/build.py <output folder>

## Licence

MIT. See [LICENSE](LICENSE).
