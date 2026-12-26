# SR0 — Desktop + Web AI Assistant

SR0 is a beginner-friendly rebuild inspired by the uploaded Mark-LVI project. It uses one local Flask/Python backend shared by a browser dashboard and a Tkinter desktop client.

## Requirements
- Windows 10/11
- Python 3.11 or newer (3.12/3.13 recommended)
- Internet connection for installing packages and using Gemini

## Quick start (web dashboard)
1. Extract this folder.
2. Double-click `run_web.bat`.
3. Wait for package installation and open `http://127.0.0.1:5050` in Chrome.
4. The first run creates `.env` from `.env.example`.
5. For AI chat, edit `.env`, set `GEMINI_API_KEY=your_new_key`, save, and restart SR0.

Create a key at https://aistudio.google.com/apikey. Do not share `.env`, commit it to Git, or put keys in screenshots. Do not reuse API keys found in the uploaded source archive; rotate them.

## Desktop client
Run `run_desktop.bat`. It starts the backend and opens the Tkinter desktop chat. For best results, start `run_web.bat` first and then run `python desktop.py` in a second terminal if you already have the backend running.

## Current working features
- Browser dashboard and separate Windows desktop chat client
- Gemini API chat when a key is configured
- Local conversation history in SQLite (loaded when the dashboard opens)
- Browser voice input using Chrome speech recognition (microphone permission required)
- Optional spoken AI replies using browser text-to-speech
- Reminder creation and completion
- CPU, memory and disk usage display
- SR0 workspace file creation for TXT, Markdown, Python, HTML, CSS and JavaScript
- Web search opened in the default browser
- Allowlisted app launching (Notepad, Calculator, Paint)

## Planned feature phases
1. **Core (included):** shared backend, web UI, desktop chat, AI connection, SQLite history.
2. **Productivity:** reminder notifications, notes, document reading, search results inside dashboard.
3. **Voice:** Browser push-to-talk and spoken replies are included in this update; desktop microphone support and optional wake word remain future work.
4. **Computer and browser tools:** permission-gated screenshots, window control and browser automation.
5. **Advanced integrations:** weather, flight lookup, YouTube summaries, messaging, video player, plugins and remote dashboard access.

The uploaded project contains modules for background monitoring, browser/computer control, code help, file processing, flight search, app launching, proactive tasks, reminders, screen processing, messaging, system monitoring, video, weather, web search and YouTube. SR0's starter implements the safe core first; those advanced modules are not falsely represented as complete yet.

## Security
- The server binds to `127.0.0.1` by default and is local-only.
- Do not change the host to `0.0.0.0` or expose it to the internet without authentication, HTTPS and access controls.
- File creation is confined to the project's `workspace` folder.
- App launching is restricted to a small allowlist.
- No unrestricted shell execution, arbitrary mouse/keyboard control, or automatic message sending is provided.

## Folder structure
```
SR0_Assistant/
  app.py                 Flask API + web server
  desktop.py             Tkinter desktop client
  sr0/                   AI, config, database and tools
  templates/index.html   Web dashboard
  static/                CSS and JavaScript
  workspace/             Files created by SR0
  data/                  SQLite database
  plugins/               Future plugin modules
  .env.example           Safe configuration template
  requirements.txt       Python dependencies
  run_web.bat            Start web dashboard
  run_desktop.bat        Start desktop client
```
