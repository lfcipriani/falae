# Architecture

How falae works inside, and why. For using and deploying the service, see [README.md](README.md).

## Overview

```
            ┌─────────────┐     ┌──────────────┐
 request →  │ api.py      │     │ falae_cli.py │  ← local testing
 (HTTP)     │ FastAPI     │     │ argparse     │
            └──────┬──────┘     └──────┬───────┘
                   └─────────┬─────────┘
                             ▼
                   ┌───────────────────┐
                   │ service.py        │  orchestrates the pipeline
                   └─────────┬─────────┘
       ┌───────────────┬─────┴─────────┬───────────────┐
       ▼               ▼               ▼               ▼
 ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌────────────┐
 │ markdown  │ → │ tts.py    │ → │ audio.py  │ → │ storage.py │
 │ + text.py │   │ Chirp 3HD │   │ ffmpeg    │   │ local / GCS│
 │ → chunks  │   │ → MP3s    │   │ concat    │   │ / Dropbox  │
 └───────────┘   └───────────┘   └───────────┘   └────────────┘
```

## Design decisions

- **Synchronous `synthesize` calls, splitting the text and joining the audio.**
  - Each request is limited to 5,000 bytes, and Google won't raise that limit. An average article (6–15 KB) takes about 2–4 requests.
  - Rejected alternatives:
    - **Long Audio Synthesis:** Pre-GA and WAV-only examples.
    - **Streaming:** no MP3 output.
    - **Gemini-TTS:** 4 KB per request, output cut off after about 11 minutes, and the voice can drift between chunks.
- **Chirp 3 HD voices.**
  - Google's top GA voice tier that isn't LLM-based, and the voice stays the same across chunks.
  - $30 per 1M characters, with the first 1M characters each month free. Every SSML tag counts toward the billed characters.
- **Minimal SSML.**
  - Only `<p>`, `<break>` and `<say-as>` (for the date) are used, plus `<prosody>` if set in `styles.py`. SSML is still Preview for Chirp 3 HD.
  - `input_format: markup` is the fallback, using GA pause tags instead.
- **Asynchronous API.** Synthesis takes 30–60 seconds, longer than callers like n8n should wait, so `POST /synthesize` validates, returns `202` with the future location, and runs the job in the background. Completion is reported through an optional webhook.
- **In-process background jobs, no queue.** Jobs are FastAPI background tasks. This keeps deployment to a single container, at the cost of losing in-progress jobs on restart. The next step, if that becomes a problem, is a persistent job queue.
- **Storage and access control are fixed per process**, from the environment. Requests can't pick the destination or bypass the key.
- **Docs:** [Chirp 3 HD](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd), [quotas](https://docs.cloud.google.com/text-to-speech/quotas), [pricing](https://cloud.google.com/text-to-speech/pricing).

## Pipeline

### 1. Input (`models.py`, `api.py`, `languages.py`)

- `Article` holds the text fields (`language`, `content`, `title`, `author`, `published_date`, `link`, `takeaways`); `SynthesisOptions` holds `voice`, `input_format`, `speaking_rate` and `max_chunk_bytes`.
- The API's `SynthesizeRequest` validates the body:
  - `extra="forbid"`, so unknown fields are a `422`.
  - A `before` validator drops optional fields that are `""`, whitespace-only or `null`, so defaults apply. Required fields still `422`.
  - `published_date` uses a lenient `wrap` validator: ISO datetimes keep only the date, and anything invalid is logged and treated as unset, since a bad date only costs the byline.
- **Languages and voices**: `LANGUAGES` and `VOICES` copy the [Chirp 3 HD](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd) lists by hand. Update them when Google changes the page.
  - The language is checked against `LANGUAGES`, ignoring case. Unsupported languages are rejected (422 from the API, an error from the CLI).
  - A bare language picks a locale: the only one if there's just one, otherwise the entry in `DEFAULT_LOCALES`.

### 2. Markdown to blocks (`markdown.py`, using `markdown-it-py`)

- Read aloud: headings (levels 1–6), paragraphs, list items (one block per item; ordered items keep their number), blockquotes, and inline code and emphasis as plain text.
- Links: the link text is read and the URL never is. Autolinks (`<https://…>`) and bare URLs are removed entirely.
- Tables: read row by row (header first), cells left to right separated by commas, with a short pause after each row. Empty cells are skipped.
  - Tables over `MAX_TABLE_ROWS` (15 data rows) or `MAX_TABLE_COLUMNS` (7 columns) are skipped entirely.
- Skipped: images, fenced code and raw HTML. `---` becomes a pause.
- Indented code blocks are turned off, so indented plain text is still read.
- Paragraphs: a blank line ends a paragraph. A single line break also ends one if the line ends like a sentence; otherwise it's soft wrapping and the lines are joined. This way plain text with one paragraph per line still splits properly.

### 3. Render and chunk (`text.py`, `styles.py`, `sentences.py`)

- Narration order: title → byline → takeaways (label, items, closing phrase, with pauses around the closing phrase) → content. The spoken intro phrases live in `INTRO_PHRASES` in `text.py`, keyed by language (`en`, `pt`, `es`, `fr`, `de`, `it`); any other language falls back to English.
- If the content starts with a heading equal to the title, that heading is skipped.
- Each block is rendered using its style in **`styles.py`**. There's one entry per block kind (`h1`…`h6`, `paragraph`, `list_item`, `blockquote`, `table_row`, `title`, `byline`, …), each with:
  - `pause_before` / `pause_after`, which become `<break>`;
  - optional `rate` / `pitch` / `volume`, which become `<prosody>`. Prosody is off by default because Google doesn't document Chirp's valid ranges.
- SSML marks paragraphs only (`<p>`). There's no `<s>`: Chirp detects sentences itself, and every tag is billed. The date uses `<say-as>`.
- Adjacent pauses (e.g. the end of a list followed by a heading) merge into the longest one.
- `markup` mode approximates pauses with `[pause short]` (under 500 ms), `[pause]` (under 1 s) and `[pause long]`, and ignores prosody.
- Blocks are packed into chunks of up to **4,500 bytes**; the API limit is 5,000. A block that's too big is split by sentence, then by word.
- Every chunk is a complete document, so no SSML element is ever split.
- The sentence splitter (`sentences.py`) only finds safe cut points inside oversized paragraphs, so it's kept minimal:
  - It splits after `.`, `!`, `?` or `…` followed by a space, unless the next word starts lowercase or the word before is an initial (`J. R. R.`).
  - Closing quotes stay with their sentence, and CJK `。！？` are recognized.
  - There are no abbreviation lists, so a rare cut can land after "Dr.". That costs only a slightly odd pause.

### 4. Synthesize (`tts.py`)

- Each chunk is sent to `synthesize_speech` with MP3 encoding, up to 4 at a time. The results come back in article order.
- Voices are named `<locale>-Chirp3-HD-<Name>`; a voice containing `-` is used as a full name. The default is `Charon`.

### 5. Join (`audio.py`)

- `ffmpeg -f concat -c copy` joins the parts into one MP3 without re-encoding.
- It writes ID3 tags (title, artist, date, language, and the link as `comment`) and deletes the temporary part files.

### 6. Store (`storage.py`)

- A `Storage` interface has three methods: `path_for` (where to write locally), `publish` (move the file to its destination and return the location) and `location_for` (the location before the job runs, for the `202` response and the webhook on failure).
- File names come from `output_filename` in `service.py`: `<date>-<title-slug>.mp3`, falling back to the first heading, then `article-<hash>`.
- `LocalStorage` writes to `FALAE_OUTPUT_DIR`. `publish` returns the file path.
- `GCSStorage` writes to a temp dir, uploads the file to the bucket as `audio/mpeg`, deletes the local copy and returns `gs://<bucket>/<file>`.
- `DropboxStorage` works the same way, uploading to `FALAE_DROPBOX_FOLDER` and returning `dropbox:/<folder>/<file>`, overwriting any existing file.
  - It authenticates with a **refresh token** plus the app key and secret, so it never expires. The SDK fetches short-lived access tokens itself.
  - Files up to 150 MB (about 2.5 hours of audio) are sent in one request; bigger ones use an upload session.
  - "App folder" access limits falae to `Apps/<app name>/`.
- `storage_from_env` builds the storage from `FALAE_STORAGE`; the API builds it once per process.

## Entry points

- **`falae/api.py`**: `POST /synthesize` and `GET /healthz`.
  - Storage, access policy and webhook are built once per process (`lru_cache`) and at startup (`lifespan`), so a bad setting, such as missing Dropbox credentials or a non-HTTP webhook URL, stops the server from starting instead of failing every request.
  - The job (`run_synthesis`) is a plain `def` background task, so the blocking TTS and ffmpeg work runs in the threadpool after the response is sent.
  - Outcomes are logged: `saved <location> (<chunks>, <billed chars>, <bytes>)` or `synthesis failed for <file>` with the traceback.
- **Access control** (`falae/auth.py`): a shared key in `X-API-Key`, compared with `hmac.compare_digest`. It applies to `POST /synthesize` only and is checked before the body is validated, so a rejected caller learns nothing about the API.
- **Webhook** (`falae/webhook.py`): one best-effort `POST` per job (10-second timeout, no retries). Failures send the exception message, never the traceback. A failed delivery is logged and doesn't affect the job.
- **`falae_cli.py`** runs the same pipeline without a server. Storage is chosen by flags; credentials come from the environment or `.env`. `--dry-run` prints the chunks without calling Google.

## Seams for testing and extension

- **`Synthesizer`** is an interface. Tests pass in a fake that returns silent MP3s, so they never call Google.
- **`Storage`** is an interface, so adding an upload destination doesn't change the rest of the pipeline. `GCSStorage` and `DropboxStorage` accept an injected client; tests pass fakes, so they never call GCS or Dropbox.

## Deployment

- One container per server, run with Docker Compose. The `Dockerfile` is based on `python:3.11-slim`, adds ffmpeg, and starts uvicorn on `$PORT`.
- The port is bound to localhost only; callers reach it over a shared Docker network (`n8n_default`) rather than the internet.
- Secrets (`.env` and the Google key file) stay on the host and are never copied into the image. Compose mounts the key read-only at `/secrets/gcp.json`.
- `local` storage writes to a host-mounted `./output` so files survive the container; `gcs` and `dropbox` keep nothing locally.
