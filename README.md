# English ⇄ Hebrew Translator (proof of concept)

A small web app that translates between English and Hebrew, built as a hands-on learning project with AI assistance (Claude).

**Live demo:** https://YOUR-GITHUB-USERNAME.github.io/hebrew-translator/

> ## ⚠️ Disclaimer
> This is a **proof of concept**, not a production service.
> - **The demo's API key expires on January 23, 2027.** After that date, translation will stop working unless the key is renewed. The code in this repository remains valid.
> - Usage is capped by daily limits and a small spend limit, so the demo may pause for the day when the limits are reached.
> - Translations are produced by AI and can contain mistakes, especially **nikud** (vowel marks) and handwritten text in pictures. Treat the output as a study aid, not as a professional translation.
> - Text and pictures you submit are sent to Claude (Anthropic) to be translated. Don't enter anything sensitive.

## Features

| English → Hebrew | Hebrew → English |
|---|---|
| Type or speak English | Record up to 30 seconds of spoken Hebrew |
| Hebrew result with optional **nikud** | Type or paste Hebrew |
| Read the Hebrew aloud (manual or automatic) | Upload or photograph Hebrew text |
| | English result, readable aloud |

Works in a normal browser on iPhone and desktop. Visitors need no account and no API key.

## Architecture

```mermaid
flowchart LR
  V["Visitor's browser<br/>(iPhone or desktop)"]
  P["GitHub Pages<br/>index.html (static page)"]
  W["Cloudflare Worker<br/>worker.js"]
  K[("Cloudflare KV<br/>daily usage counters")]
  C["Claude API<br/>(Anthropic)"]
  B["Browser speech features<br/>voice input and read-aloud"]

  P -- "1. loads page" --> V
  V -- "2. text, Hebrew or picture<br/>(HTTPS POST, no key)" --> W
  W -- "3. check allowed site<br/>and daily limits" --> K
  W -- "4. fixed prompt + secret API key" --> C
  C -- "5. translation (JSON)" --> W
  W -- "6. Hebrew or English result" --> V
  V <-. "audio is handled by the browser,<br/>never sent to this app's server" .-> B
```

A static image of the same diagram is in [`docs/architecture.png`](docs/architecture.png).

**Why a server in the middle?** A web page cannot safely hold an API key: anyone could read it from the page's code and spend the account's money. The page therefore talks to a small Cloudflare Worker, which holds the key as an encrypted secret and makes the call to Claude on the page's behalf.

## Security design

| Concern | What this project does |
|---|---|
| Key exposure | The Anthropic API key exists only as an encrypted Cloudflare secret. It is never in the page, the repository or the browser. |
| Other sites using the service | The Worker accepts requests only from the demo's own web address (CORS allow-list). |
| Use as a free general chatbot | Prompts are fixed inside the Worker. Visitors can only send text to translate, never their own instructions. |
| Prompt injection via the text or picture | Input is wrapped as data to translate, and output is parsed as strict JSON and trimmed to expected fields. |
| Runaway cost | Per-visitor and overall daily limits (stored as counters in Cloudflare KV), input size limits, and a low monthly spend limit on the API account. |
| Abuse by one visitor | The per-visitor limit is checked first, so one person hitting their limit cannot use up everyone's daily share. (Testing caught an earlier version where it could.) |
| Data kept | Only anonymous counters, which expire after about a day. No text or pictures are stored by the Worker. |

The allow-list stops other websites from calling the Worker from a browser, but it is not a lock against someone calling the Worker directly. The limits and spend cap are the real protection.

## Tech stack

- **Front end:** a single HTML file with plain JavaScript and CSS. Voice input uses the browser's speech recognition. Read-aloud uses the browser's text-to-speech.
- **Back end:** Cloudflare Workers, with Workers KV for counters.
- **AI:** Claude through the Anthropic API.
- **Hosting:** GitHub Pages for the page, Cloudflare for the Worker.

## Files

| File | Purpose |
|---|---|
| `index.html` | The web page |
| `worker.js` | The Cloudflare Worker (contains no secrets) |
| `wrangler.toml` | Optional settings for command-line deployment |
| `SETUP.md` | Step-by-step guide to run your own copy |
| `docs/` | Architecture diagram (image and source) |

## Run your own copy

See [SETUP.md](SETUP.md). You will need your own Anthropic API key and a free Cloudflare account.

## Known limitations

- Voice input quality and Hebrew support depend on the visitor's browser and device.
- Reading Hebrew aloud needs a Hebrew voice installed on the device (common on iPhone, often missing on Windows by default).
- Nikud and handwriting are the least reliable parts.
- Shared daily limits mean the demo can be unavailable once they are reached.

## About this project

I built this as a first project in AI-assisted development: describing what I wanted, testing it, and fixing problems as they appeared. Claude helped write the code. The architecture, account setup, security settings and testing were done hands-on.
