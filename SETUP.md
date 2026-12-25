# Setup guide: run your own copy

This guide walks through deploying your own copy of the English ⇄ Hebrew translator described in [README.md](README.md).

## How it works

```
Visitor's browser  ──►  Cloudflare Worker (worker.js)  ──►  Claude API
 (index.html)            holds the secret key,                (Anthropic)
                         applies daily limits
```

The page (`index.html`) never sees the API key. The Worker holds the key, only accepts requests from your website, sends fixed translation instructions of its own (so it can't be used as a general chatbot), and stops after a daily limit so costs stay small.

## Files

| File | What it is |
|---|---|
| `index.html` | The web page. Host it anywhere that serves static files, for example GitHub Pages. |
| `worker.js` | The server code that runs on Cloudflare Workers. |
| `wrangler.toml` | Optional settings for command-line deployment. Not needed if you use the dashboard. |

## Setup (about 30 to 45 minutes)

### 1. Create the Anthropic API account and key
1. Go to **console.anthropic.com** and sign up. This is separate from a Claude chat subscription.
2. Add a small amount of credit (billing page). Check the minimum shown there.
3. Set a **monthly spend limit** in the account's limits or billing settings. Choose a low number.
4. Create an **API key** (name it something like `hebrew-demo`). Copy it once and keep it somewhere private. Never put it in `index.html`, in GitHub, or in a chat.

### 2. Deploy the Worker on Cloudflare
1. Sign up free at **cloudflare.com**, then open **Workers & Pages** and create a Worker. Name it, for example, `hebrew-translator-api`.
2. Choose **Edit code**, delete the sample code, paste in all of `worker.js`, and **Deploy**.
3. Create the counter store: **Storage & Databases → KV → Create a namespace** named `LIMITS`.
4. Open your Worker → **Settings → Bindings → Add → KV namespace**. Variable name: `LIMITS`. Pick the namespace you just made.
5. Open **Settings → Variables and Secrets** and add:
   - `ANTHROPIC_API_KEY` as a **Secret**: paste your key.
   - `ALLOWED_ORIGINS` as **Text**: your website address, for example `https://YOUR-USERNAME.github.io` (no trailing slash, no folder path). You can list several, separated by commas. Add `http://localhost:8000` too if you want to test on your own computer.
   - Optional text variables: `DAILY_LIMIT` (default 300), `PER_IP_LIMIT` (default 20), `MODEL` (default `claude-sonnet-5-5`; `claude-haiku-5-5` is cheaper).
6. Deploy again. Copy the Worker address, which looks like `https://hebrew-translator-api.YOURNAME.workers.dev`. Opening it in a browser should show "Hebrew translator API is running."

(Menu names on Cloudflare's dashboard change from time to time. If something is called something slightly different, look for the closest match.)

### 3. Point the page at your Worker
Open `index.html`, find this line near the bottom, and replace the address with your Worker's address:

```js
const API_URL = "https://YOUR-WORKER-NAME.YOUR-ACCOUNT.workers.dev";
```

### 4. Publish the page on GitHub Pages
1. Create a GitHub repository (for example `hebrew-translator`) and upload the files from this project. Do **not** upload any file containing your key. `worker.js` is safe to upload because it contains no secrets.
2. In the repository: **Settings → Pages → Deploy from a branch → main / root → Save**.
3. After a minute, your page is at `https://YOUR-USERNAME.github.io/hebrew-translator/`. Make sure `ALLOWED_ORIGINS` in step 2 is `https://YOUR-USERNAME.github.io`.

### 5. Test
- English → Hebrew with and without nikud, and with read-aloud.
- Hebrew → English by typing Hebrew, by recording, and with a picture.
- Open it on an iPhone in Safari. Tap **Share → Add to Home Screen** if you like.

## API key expiry

Anthropic console keys can be created with an expiry date. When a key expires, translation stops with a "service returned an error" message until you create a new key and replace the `ANTHROPIC_API_KEY` secret in Cloudflare (Worker → Settings → Variables and Secrets → edit → paste the new key → deploy). The demo described in the README uses a key that expires on **January 23, 2027**.

## Costs and safety

- Each translation costs a fraction of a cent. Check current prices on the Anthropic pricing page.
- Your protection is layered: the spend limit in the Anthropic console, `DAILY_LIMIT`, `PER_IP_LIMIT`, and the Worker's own fixed instructions. The "allowed website" check blocks other websites but is not a lock against someone calling the Worker directly, so the limits matter.
- If you ever suspect the key leaked, delete it in the Anthropic console and create a new one, then update the secret in Cloudflare.
- The Worker stores only counters (no text or pictures) and they expire after about a day.
- Visitors' text and pictures are sent to Claude to be translated. The page says so in its footer.

## Known limits

- Voice input uses the browser's built-in speech recognition. It works best in Chrome, Edge and Safari, and Hebrew accuracy varies by device.
- Reading Hebrew aloud needs a Hebrew voice on the visitor's device. Many Windows PCs need one installed (Settings → Time & Language → Language & region → add Hebrew with Text-to-speech).
- Nikud and handwriting are the least reliable parts. Treat results as a study aid.
- Pictures are shrunk and sent as JPEG. iPhone photos in HEIC format are converted by Safari when picked from the photo library.
- Daily limits are shared by all visitors. When the demo reaches its limit, visitors see a friendly message until the next day.
