# MeetBuddy

Chrome extension that captures Google Meet captions and sends them to a small Node server. The server summarizes the transcript with OpenAI and emails the summary. It reads the captions already on the page and does not use the microphone.

## What it does

1. Notice when a Google Meet tab is open
2. Turn captions on and keep each line once it stops changing
3. When the meeting ends, or when you press **Send summary**, post the transcript to the local server
4. Summarize it and mail the result

## Stack

- Chrome extension, Manifest V3: Meet page script plus a popup
- Node.js and Express for the API
- OpenAI for the summary
- Nodemailer for mail

## Server

```bash
cd server
npm install
copy .env.example .env
npm start
```

Fill in `server/.env`:

```text
OPENAI_API_KEY=your_openai_api_key
SMTP_HOST=your_smtp_host
SMTP_PORT=587
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
```

Optional settings: `OPENAI_MODEL` (default `gpt-4o-mini`), `SMTP_FROM` (defaults to `SMTP_USER`), `PORT` (default 3001), and `SUMMARY_MAX_CHARS` (default 24000; longer transcripts are truncated before the summary).

The API listens on `http://127.0.0.1:3001`. `server/.env` is listed in `.gitignore`.

- `GET /health` - server is up
- `POST /api/summarize` - body `{ "transcript", "to" }`, returns the summary after the mail is sent

Try it without the extension:

```bash
curl -X POST http://127.0.0.1:3001/api/summarize \
  -H "Content-Type: application/json" \
  -d '{"transcript": "Asha: ship the demo Friday. Ravi: I will book the room.", "to": "you@example.com"}'
```

A missing transcript or an invalid `to` address returns `400` with an `error` message.

Run `npm run dev` instead of `npm start` to restart the server automatically when a file changes (Node 18.11 or newer).

Unknown routes return `{ "error": "not found" }` with status 404.

## Extension

1. Open `chrome://extensions/`
2. Turn on Developer Mode
3. Choose **Load unpacked** and select the `extension` folder
4. Join a Google Meet, open the MeetBuddy popup, and save the email that should receive the summary

Captions have to be visible in Meet. The page script clicks **Turn on captions** when that button is on screen.

## Layout

```text
extension/          # Manifest V3 extension
server/             # summary and email API
```

## How captions become a summary

1. `content.js` watches the Meet DOM, turns captions on when needed, and waits until a caption line stops changing (`STABLE_MS`) before sending it.
2. `background.js` keeps the meeting transcript in memory and talks to the popup.
3. When you click **Send summary** (or the meeting ends), the extension posts `{ transcript, to }` to `POST /api/summarize`.
4. The server calls OpenAI for a short summary, then Nodemailer sends the email using your SMTP settings.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No captions captured | Captions must be visible in Meet. Reload the Meet tab after loading the extension. |
| Popup says server down | Start `server/` with `npm start` and open `http://127.0.0.1:3001/health`. |
| Summary API fails | Confirm `OPENAI_API_KEY` in `server/.env`. |
| Email not received | Confirm SMTP host/user/pass and that the “to” address in the popup is correct. |
| Wrong Meet tab | Open the popup while the Google Meet tab is focused. |

## Limits

- Request bodies are capped at 1 MB.
- Transcripts longer than `SUMMARY_MAX_CHARS` (24000 by default) are truncated before they go to OpenAI, so very long meetings are summarized from the start of the transcript.
- The OpenAI call gives up after `OPENAI_TIMEOUT_MS` (60000 by default) and the API returns a `500` with the error.

Privacy note: the extension never uses the microphone. It only reads caption text already shown on the page and sends that text to your local server.

<!-- refreshed: 2026-11-02 -->
