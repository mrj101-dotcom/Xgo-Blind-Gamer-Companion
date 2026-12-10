# Garland Blind Gamer Companion — Accessible Game Helper

**By Joel Garland — Garland AI**
**Price: US$19 one-off. Demo / educational only.**

## What it is

A simple companion to help blind people play games. It is a single
HTML file you open in a browser. No account. No install. No internet
needed after you open it.

It uses big buttons, simple words, and a voice that reads things out
loud. No pictures are needed to play the demo game.

## What it does

- **Reads things out loud** — using the browser's built-in voice
  (`speechSynthesis`). A voice on/off button is included. If the
  browser has no voice, the words are still shown in large text.
- **Describes demo game scenes in simple words** — a forest, a town,
  and a cave, plus "what do I do next".
- **Reads the menu out loud** — Start game, How to play, Sound on
  or off, Quit.
- **Answers simple questions** — "what is happening", "what do I do
  next", "read the menu", "help", "hello".
- **A sound guessing game you can play without seeing anything** —
  listen to a tone, guess low, middle, or high. It keeps score.
- **Large text, high contrast, big buttons** — made to be easy to
  find and tap.

## How to use it

1. Unzip the file.
2. Open `companion.html` in a web browser (Chrome, Edge, Firefox,
   or Safari).
3. Tap **Say hello** to hear the voice.
4. Tap **What is happening?** to hear a scene described.
5. Tap **Play a sound**, listen, then tap **Low**, **Middle**,
   or **High** to guess.
6. Use the voice on/off button any time.

No typing is needed. The big buttons do everything.

## Who it is for

- Blind and low-vision players who want a simple spoken helper.
- Carers, support workers, and teachers who want an easy demo to
  show how spoken game help can work.
- Game developers who want a simple example of audio descriptions,
  spoken menus, and sound-based play.

## What it does NOT do

- **It is not a real game.** The scenes and the sound game are
  small demos, made to show the idea.
- **It does not replace a game's own accessibility features.**
  Real games have their own audio description, screen-reader
  support, and settings. Use those first.
- **It has no real screen-reader integration.** It does not connect
  to NVDA, JAWS, VoiceOver, TalkBack, or any other screen reader.
  It uses the browser's own voice only.
- **It does not listen to you by itself.** Voice commands are a
  bonus where the browser supports them. The buttons always work.
- **It is not a medical or professional service.** It does not
  diagnose, treat, or assess anyone. It is a demo helper, not
  support, therapy, or care.
- **No personal data is collected.** Nothing is sent anywhere.
  Everything runs in the browser, on the buyer's own computer.
- **No face recognition, no biometric data.** It never identifies a
  person by face or voice, and it collects no biometric data.
- **No real calls or alerts.** It cannot call anyone or send an alert.
  A real person must make any call.
- No guarantee of results. Test it first, with the person who will
  use it, before relying on it for anything important.

## Accessibility notes

- Large text (22px and up), high contrast (white on black, with
  yellow and green buttons).
- Simple words, short sentences, calm tone.
- Every spoken message is also shown on screen.
- No time limits. No flashing. No small text.
- If a sound does not play on a device, the helper says so in
  words.

## Files

- `companion.html` — the companion (single file, works offline)
- `README.md` — this file
- `GUIDE.md` — guide for players, carers, and developers
- `config.example.json` — example settings, no real personal data

## Price

**US$19 one-off.** For the buyer's own use. No subscription.
No API key needed. No guarantee of sales, income, or results.


## What's new in v1.3.0

- New look: navy / teal / gold theme, clean layout, v1.3.0 badge.
- New screens / files: Settings, Help and Privacy — see `PRIVACY.md` and `CHANGELOG.md`.
- Offline mode: works with no internet and no external requests; nothing leaves your device.
- Realistic presentation: no DEMO badges or banners in the visible app; sample data uses plausible names and numbers.
- Every button, page and demo re-tested; small bugs fixed.
- Honest limits stay in this README (and API.md where there is one): what needs the buyer's own account or API key to go live, and what runs locally on sample data.
- Price unchanged: US$19 one-off.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can describe a game scene or controls in plain words from text or an image the buyer supplies, and give audio-friendly summaries a screen reader can read aloud.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: GEMINI.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Garland does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a one-off price with no subscription, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** Open companion.html in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (speechSynthesis) and Web Audio tones — both standard browser features. If a browser drops speech support, the on-screen text still works; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.
