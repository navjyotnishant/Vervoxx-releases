# Vervoxx

Vervoxx writes a live transcript of your Teams, Zoom or in-person meetings, entirely on your Mac.
It can also write the minutes for you.

This repository holds the signed Mac builds and the feed that Vervoxx checks for updates.
The source code is private.

## What it does

- **Live transcript on your Mac.** Speech is turned into text on your computer with
  [whisper.cpp](https://github.com/ggerganov/whisper.cpp). No audio or text is sent anywhere to do this.
- **No meeting bot.** Vervoxx listens to your meeting app's sound and your microphone. Nobody extra
  joins the call. It starts by itself when a Teams or Zoom meeting starts, and you can start it
  by hand for any other call or an in-person meeting.
- **Never saves audio.** Only the text is kept. Meeting audio is never written to disk.
- **Tells speakers apart.** Lines are labelled Me, Speaker 1, Speaker 2 and so on. You can name a
  voice once, and Vervoxx recognises it in later meetings.
- **Languages.** English, Hinglish and "Translate to English" are installed with the app. Hindi and
  other languages can be downloaded from Settings. You can also use your own Whisper model.
- **Minutes (optional).** Vervoxx can write a summary, decisions and action items. You choose the
  model: one that runs on your Mac through [Ollama](https://ollama.com) (the text stays on your
  computer), your own Claude or OpenAI API key, or your Claude Code, Cursor or Codex subscription.
  No model is installed with Vervoxx. You can also give it your own summary template or skill.
- **Calendar.** Paste your calendar's ICS link (Outlook, Google or iCloud). Vervoxx then names each
  transcript after the meeting and shows your week with links to transcripts and minutes.
- **Your files.** Transcripts and minutes are Markdown files in `~/Documents/Vervoxx`.
  Meetings older than the number of days you choose (60 by default) go to the Trash.
- **AI tools (optional).** Claude Desktop, Claude Code, Cursor and other tools can read your
  transcripts through Vervoxx's local, read-only MCP server, if you add it to them.
- **No telemetry.** Vervoxx sends no usage data.

## Install on a Mac

You need a Mac with Apple silicon (M1 or later) and macOS 14.2 or later.

1. Open the [latest release](https://github.com/navjyotnishant/Vervoxx-releases/releases/latest)
   and download `Vervoxx_<version>_mac.zip`.
2. Open the zip file, then drag **Vervoxx** into your **Applications** folder.
3. Open Vervoxx from Applications.
4. The first time, macOS may say it cannot verify the developer. This build is signed but not yet
   notarized by Apple. To open it:
   - Click **Done** (not **Move to Trash**).
   - Open **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to
     the message about Vervoxx. Confirm with your password or Touch ID.

   You only need to do this once.
5. Follow the setup screen. Vervoxx asks for two permissions:
   - **Microphone**, to hear you.
   - **System Audio Recording Only**, to hear the other people in the call. Vervoxx never records
     your screen.

## Updates

Open **Settings › Updates** and click **Check now**, or turn on automatic updates there. Vervoxx
downloads the new version, checks its signature, and uses it after a restart.

## Windows

A Windows version is being built and is not released yet.

## Please tell people you're transcribing

Depending on where you are, recording or transcribing a conversation may need everyone's consent.
Always tell the people in the meeting before you start Vervoxx.
