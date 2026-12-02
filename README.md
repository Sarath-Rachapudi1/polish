<p align="center">
  <img src="assets/banner.png" alt="Polish: tap a key and your message comes back polished" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Sarath-Rachapudi1/polish/raw/main/downloads/Polish-5.3.dmg"><b>Download for Mac</b></a> ·
  <a href="#watch-the-intro">Watch the intro</a> ·
  <a href="#install">Install</a> ·
  <a href="#shortcuts">Shortcuts</a> ·
  <a href="https://sarath-rachapudi1.github.io/polish/">Website</a>
</p>

**Polish** is a free, open-source Mac app that fixes your writing where you type it. Tap **Right ⌥** in Slack, Microsoft Teams, Gmail, Notes, Google Docs or any other text box, and your message is rewritten with correct grammar and a professional tone, then pasted back in place. It reads the window for context, understands Hinglish, and uses the AI provider you choose with your own key.

## Watch the intro

<a href="https://claude.ai/artifact/WgopQ9xNvgTYkXrEWFJ28j">
  <img src="assets/video-poster.png" alt="Watch the 50-second intro to Polish" width="100%">
</a>

## Shortcuts

| Key | What it does |
| --- | --- |
| Tap **Right ⌥** | Fix the text in the box you're typing in: grammar and a professional rewrite, pasted back in place |
| Hold **Right ⌥** | Open the tone picker, then press **1–7**: Professional, Friendly, Shorter, Firm, Apologetic, Bullet points, Grammar only |
| Tap **Right ⌘** | Draft a reply: type a few rough notes and Polish writes a reply that fits the conversation |
| **⌃⇧U** | Undo: put your original text back |
| **Esc** | Cancel a rewrite in progress |

## Screenshots

| While it works | When it's done | Tone picker |
| :---: | :---: | :---: |
| <img src="assets/hud-busy.png" width="280" alt="Polish card while working"> | <img src="assets/hud-ok.png" width="280" alt="Polish card when done"> | <img src="assets/hud-picker.png" width="280" alt="Tone picker"> |

| Menu-bar panel | Setup guide |
| :---: | :---: |
| <img src="assets/panel.png" width="300" alt="Polish menu-bar panel"> | <img src="assets/ob-ai.png" width="420" alt="Polish setup guide, Connect your AI step"> |

## Install

Polish runs on Macs with Apple Silicon (M1 and later).

1. **Download** [Polish-5.3.dmg](https://github.com/Sarath-Rachapudi1/polish/raw/main/downloads/Polish-5.3.dmg), open it and drag **Polish** into **Applications**.
2. **Open it the first time.** Polish isn't notarized by Apple yet, so macOS may block it. Go to **System Settings › Privacy & Security** and click **Open Anyway**.
3. **Allow two permissions** when the setup guide asks: **Accessibility** (to read and paste text) and **Screen Recording** (so it can see the conversation for context and replies).
4. **Add your AI key.** Pick a provider, paste your key, and Polish tests it before you finish.

The setup guide takes about two minutes and picks up where you left off if you close it.

```
SHA-256 (Polish-5.3.dmg) = 95555e04d0ce19b55ae51f26b322b3c2ec39a5277438f4b69b837a423079b48e
```

## Use the AI you already pay for

OpenAI · Anthropic Claude · Google Gemini · xAI Grok · DeepSeek · Mistral · Groq · OpenRouter · Ollama (runs on your Mac) · any OpenAI-compatible endpoint

Your key is stored in a private file on your Mac (`~/Library/Application Support/Polish/`). Your text, and a screenshot of the window if you allow it, go only to the provider you pick.

## How it works

1. **Read:** grabs the text from the box you're typing in.
2. **Context:** looks at the window so it knows who you're writing to.
3. **Rewrite:** your AI provider fixes it. Hinglish in, clear English out.
4. **Paste:** drops the new text in place and restores your clipboard.

## This repository

```
index.html                 the Polish website (served by GitHub Pages)
assets/                    app icon, banner and real screenshots of the app
downloads/Polish-5.3.dmg   the Mac installer
```

The app's source code is coming to this repository soon.

To publish the website: **Settings › Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and save. It goes live at https://sarath-rachapudi1.github.io/polish/.

## Credits

Made by Sarath.
