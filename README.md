# falae

falae turns an article into a single narrated MP3. Send it an article in Markdown over HTTP; it reads the title, byline, key takeaways and body aloud with a Google Cloud Text-to-Speech [Chirp 3 HD](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd) voice, and saves the MP3 to a local folder, a Google Cloud Storage bucket or Dropbox.

- Synthesis runs in the background: the API answers `202 Accepted` right away with where the file will be, and can call a webhook when it's done.
- A CLI (`falae_cli.py`) runs the same pipeline without a server.
- Cost: Chirp 3 HD is $30 per 1M characters, with the first 1M characters each month free (approx. 90 articles/month). A 10k-character article costs about $0.30. See [pricing](https://cloud.google.com/text-to-speech/pricing).
- This service takes care of converting Markdown to chunks of content containing audio markup. It will concat all the audio chunks later with ffmpeg.

How it works inside, and why, is in [ARCHITECTURE.md](ARCHITECTURE.md).

## How do I use it?

I host this service in my VPS in the same network as my self-hosted n8n. I have some workflows on n8n that send requests to the service to request audio generation, such as my reading list articles, that later gets stored in my Dropbox so I can listen to them conveniently when I'm doing my chores, for example. For personal use, you get high quality generated audio for free.

## API

### `POST /synthesize`

Queues an article for synthesis. Send a JSON body:

```sh
curl -X POST localhost:8013/synthesize \
  -H 'Content-Type: application/json' -H 'X-API-Key: YOUR_KEY' \
  -d '{"language": "en-US", "title": "My article", "content": "# My article\n\nFirst paragraph."}'
```


| Field            | Required | Default  | Notes                                                                                                                                                                                                        |
| ---------------- | -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `language`       | yes      | —        | BCP-47 locale, e.g. `en-US`, or a bare language such as `en` (see [Languages](#languages-and-voices)). Selects the voice and the language of the spoken intro.                                               |
| `content`        | yes      | —        | The article in Markdown. Plain text is supported, but if you use Markdown, falae will render audio markup so the reading is more natural.                                                                    |
| `title`          | no       | —        | Read first. If the content starts with the same heading, that heading isn't read twice.                                                                                                                      |
| `author`         | no       | —        | Read in the byline ("By …").                                                                                                                                                                                 |
| `published_date` | no       | —        | `YYYY-MM-DD`, or an ISO datetime such as `2026-11-15T10:30:00Z` (only the date is kept). Read in the byline and used in the file name. An invalid date is ignored and logged instead of failing the request. |
| `takeaways`      | no       | —        | Markdown. Read after the byline, before the content, introduced by "Key takeaways." and closed by "Now, the article."                                                                                        |
| `link`           | no       | —        | Never read aloud; stored in the MP3's `comment` tag.                                                                                                                                                         |
| `voice`          | no       | `Charon` | A Chirp 3 HD voice name, e.g. `Kore`, or a full voice name such as `en-US-Chirp3-HD-Kore`.                                                                                                                   |
| `input_format`   | no       | `ssml`   | `ssml` or `markup`. Use `markup` if SSML (Preview for Chirp 3 HD) misbehaves.                                                                                                                                |
| `speaking_rate`  | no       | `1.0`    | Between `0.25` and `2.0`.                                                                                                                                                                                    |


- Optional fields can be sent as `""`, a whitespace-only string or `null`; they count as not sent and get their default. This suits callers such as n8n that send empty fields.
- Unknown fields get a `422` that names them, so a typo such as `takeaway` is caught instead of silently dropped.
- An empty `language` or `content`, an unsupported language or an out-of-range `speaking_rate` gets a `422`.

**Response: `202 Accepted`**

```json
{"status": "accepted", "location": "gs://your-bucket/2026-11-15-my-article.mp3"}
```

`location` is where the MP3 will appear when synthesis finishes, usually 30–60 seconds later. Its form depends on the storage: a file path (`local`), `gs://<bucket>/<file>` (`gcs`) or `dropbox:/<folder>/<file>` (`dropbox`).

- The file is named `<date>-<title-slug>.mp3`. Without a date the prefix is dropped; without a title it uses the first heading in the content, then `article-<hash>`.
- Sending the same article again overwrites its file.

**Errors**


| Status | When                                                                                            |
| ------ | ----------------------------------------------------------------------------------------------- |
| `401`  | `FALAE_API_KEY` is set and the `X-API-Key` header is missing or wrong. Checked before the body. |
| `422`  | The body is invalid (see above).                                                                |


Failures during synthesis happen after the `202`, so they're reported in the logs (`synthesis failed for <file>`) and to the webhook, if set.

### `GET /healthz`

Returns `{"status": "ok"}`. Needs no API key.

### Webhook

If `FALAE_WEBHOOK_URL` is set, each finished job `POST`s JSON to it:

```json
{"storage": "gcs", "file_path": "gs://your-bucket/2026-11-15-my-article.mp3", "message": "The audio file is ready for you!"}
```

- `storage` is `local`, `gcs` or `dropbox`; `file_path` is the same value as `location` in the `202` response.
- On failure, `message` is the error message, and `file_path` is where the file would have been.
- Delivery is best effort: one attempt with a 10-second timeout, no retries. A failed delivery is logged (`webhook delivery failed for <file>`).

### What gets read aloud

- Headings, paragraphs, list items, blockquotes and tables (row by row, header first). Inline code and emphasis are read as plain text.
- Link text is read; URLs never are. Bare URLs and autolinks are dropped.
- Skipped: images, code blocks, raw HTML, and tables with 15 or more data rows or 7 or more columns. `---` becomes a pause.

### Languages and voices

Every [Chirp 3 HD](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd) language and voice is supported. The language is matched ignoring case. A bare language picks a locale: the only one if there's just one, otherwise a default (`en` → `en-US`, for example).

The spoken intro (byline, takeaways label and closing phrase) is translated for English, Portuguese, Spanish, French, German and Italian; other languages use the English phrases. The article itself is always read in the language you send.

## Configuration

All settings are environment variables, usually kept in `.env`:

```sh
cp .env.sample .env   # then fill in the values you need
```

`.env.sample` lists every setting with comments. `.env` is git- and docker-ignored. It's read by `docker compose`, by `uvicorn --env-file .env`, and by `falae_cli.py`. Variables already set in your shell take precedence.


| Variable                                                                           | Default             | Notes                                                                                                                                                            |
| ---------------------------------------------------------------------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FALAE_STORAGE`                                                                    | `local`             | Where MP3s go: `local`, `gcs` or `dropbox`. Fixed per server; requests can't choose.                                                                             |
| `FALAE_OUTPUT_DIR`                                                                 | `output`            | Used when `FALAE_STORAGE=local`. Ignored by `compose.yaml`, which writes to `./output`.                                                                          |
| `FALAE_GCS_BUCKET`                                                                 | `com-talleye-falae` | Used when `FALAE_STORAGE=gcs`. See [Google Cloud setup](#google-cloud-setup).                                                                                    |
| `FALAE_DROPBOX_FOLDER`                                                             | app folder root     | Used when `FALAE_STORAGE=dropbox`, e.g. `/falae`. Created on the first upload.                                                                                   |
| `FALAE_DROPBOX_APP_KEY`, `FALAE_DROPBOX_APP_SECRET`, `FALAE_DROPBOX_REFRESH_TOKEN` | —                   | Required when `FALAE_STORAGE=dropbox`; if any is missing the server won't start. See [Dropbox setup](#dropbox-setup).                                            |
| `FALAE_API_KEY`                                                                    | —                   | Required value of the `X-API-Key` header on `POST /synthesize`. Unset means no key is needed (a warning is logged). Generate one with `openssl rand -base64 32`. |
| `FALAE_WEBHOOK_URL`                                                                | —                   | `http` or `https` URL notified when each job finishes. Anything else stops the server at startup. The CLI ignores it.                                            |
| `GOOGLE_APPLICATION_CREDENTIALS`                                                   | —                   | Absolute path (no `~`) to a Google credentials JSON file. See [Google Cloud setup](#google-cloud-setup).                                                         |
| `FALAE_PORT`                                                                       | `8013`              | Docker Compose only: host port, bound to `127.0.0.1`.                                                                                                            |


## Local development

### Prerequisites

- **Python 3.11 or newer.**
- **ffmpeg** on your `PATH`, used to join the audio parts. On macOS: `brew install ffmpeg`. Tests that need it are skipped if it's missing.
- **Google Cloud credentials**, only for real synthesis. `--dry-run` and the tests never call Google. Install the [gcloud CLI](https://cloud.google.com/sdk/docs/install), then follow [Google Cloud setup](#google-cloud-setup).

### Install

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
cp .env.sample .env
```

This installs the package in editable mode, plus `pytest` and `httpx` for the tests.

### Run the tests

```sh
pytest
```

The tests use fakes for Google TTS, GCS and Dropbox, so they need no credentials or network access, and they ignore `.env`.

### Run the HTTP service

```sh
uvicorn falae.api:app --reload --port 8013 --env-file .env
curl localhost:8013/healthz
```

Then send articles to `POST /synthesize`. With the default `FALAE_STORAGE=local`, MP3s are written to `./output`.

### Run the CLI

```sh
./falae_cli.py --language en-US --content-file article.md \
  --title "My article" --author "Jane Doe" --date 2026-11-11 \
  --link https://example.com/article --takeaways-file takeaways.md
```

- Add `--dry-run` to print the chunks sent to Google without calling it.
- `--content-file -` (the default) reads the article from stdin.
- Other options: `--voice`, `--format` (`ssml` or `markup`), `--speaking-rate` and `--output-dir` (default `output`). See `./falae_cli.py --help`.
- Storage is chosen with flags, not `FALAE_STORAGE`: `--storage gcs` uploads to GCS (`--bucket` picks the bucket), and `--storage dropbox` uploads to Dropbox (credentials from `FALAE_DROPBOX_*`; `--dropbox-folder` overrides `FALAE_DROPBOX_FOLDER`).
- The script runs with `python3` from your `PATH`, so activate the virtualenv first.

## Google Cloud setup

falae always needs the Text-to-Speech API, and with `FALAE_STORAGE=gcs`, a bucket it can write to. Do this once per project. You need Owner (or equivalent) on the project, and billing must be enabled.

```sh
PROJECT_ID=your-project-id
BUCKET=your-bucket-name            # globally unique; set FALAE_GCS_BUCKET to it
gcloud config set project "$PROJECT_ID"

# 1. Enable the APIs.
gcloud services enable texttospeech.googleapis.com storage.googleapis.com

# 2. Create the bucket (skip if it exists, or if you don't use GCS storage).
gcloud storage buckets create "gs://$BUCKET" --location=us-central1 --uniform-bucket-level-access

# 3. Create a service account for falae.
gcloud iam service-accounts create falae --display-name="falae"
SA="falae@$PROJECT_ID.iam.gserviceaccount.com"

# 4. Let it write and overwrite objects in the bucket.
gcloud storage buckets add-iam-policy-binding "gs://$BUCKET" \
  --member="serviceAccount:$SA" --role=roles/storage.objectUser
```

- `roles/storage.objectCreator` isn't enough: re-synthesizing an article overwrites its file, which needs delete permission.
- **Text-to-Speech** has no per-resource permissions: a service account in a project with the API enabled can call it. If you get `PERMISSION_DENIED` from TTS, grant the service account the *Cloud Text-to-Speech API User* role on the project.

### Credentials: a key file (servers and the CLI)

```sh
mkdir -p ~/.config/falae
gcloud iam service-accounts keys create ~/.config/falae/key.json --iam-account="$SA"
chmod 600 ~/.config/falae/key.json
```

Then set `GOOGLE_APPLICATION_CREDENTIALS=/absolute/path/to/key.json` in `.env`. The path must be absolute, with no `~`.

- A key is a long-lived password: never commit it or copy it into the image. Rotate it with `gcloud iam service-accounts keys list --iam-account="$SA"` and `keys delete`.
- If key creation fails with `constraints/iam.disableServiceAccountKeyCreation`, your organization blocks keys (the default for newer organizations). Use your own login below, or ask an org admin for an exception.

### Credentials: your own login (local development)

```sh
gcloud auth application-default login
gcloud auth application-default set-quota-project "$PROJECT_ID"   # bills TTS calls to this project
```

Leave `GOOGLE_APPLICATION_CREDENTIALS` empty. The CLI and uvicorn find this login automatically, and `compose.yaml` mounts `~/.config/gcloud/application_default_credentials.json`. Your user needs access to the bucket; project Owners already have it.

## Dropbox setup

Only needed with `FALAE_STORAGE=dropbox` (or `--storage dropbox`). Do this once. Google credentials are still needed for Text-to-Speech.

1. In the [Dropbox App Console](https://www.dropbox.com/developers/apps), create an app with **Scoped access** and **App folder** access. falae then sees only `Apps/<app name>/`, not the rest of your Dropbox.
2. On the **Permissions** tab, tick `files.content.write` and click **Submit**. Do this before step 4: a token only carries the scopes enabled when it was issued.
3. On the **Settings** tab, copy the **App key** and **App secret**.
4. Get a refresh token. Open this URL in a browser, approve, and copy the code shown:
   ```
    https://www.dropbox.com/oauth2/authorize?client_id=APP_KEY&response_type=code&token_access_type=offline
   ```

   Then exchange the code (it's valid for a few minutes) and copy `refresh_token` from the response:
   ```sh
   curl https://api.dropboxapi.com/oauth2/token \
     -d code=CODE -d grant_type=authorization_code -u APP_KEY:APP_SECRET
   ```
5. Put the three values in `.env` as `FALAE_DROPBOX_APP_KEY`, `FALAE_DROPBOX_APP_SECRET` and `FALAE_DROPBOX_REFRESH_TOKEN`, and optionally set `FALAE_DROPBOX_FOLDER` (relative to the app folder; empty means the app folder itself).

- The refresh token doesn't expire, but it stops working if you revoke the app's access in your Dropbox settings or change its permissions. Treat it like a password.
- An existing file with the same name is overwritten.

## Deploy

falae is meant to run on a server (e.g. a VPS) with Docker Compose, next to the service that calls it, such as n8n.

1. Install Docker with the Compose plugin and clone this repository.
2. Set up [Google Cloud](#google-cloud-setup) with a key file, and [Dropbox](#dropbox-setup) if you use it.
3. Create `.env` from `.env.sample`. Set at least `FALAE_STORAGE`, `GOOGLE_APPLICATION_CREDENTIALS` and `FALAE_API_KEY`, plus the variables for your storage.
4. Restrict the secrets to your user: `chmod 600 .env /path/to/key.json`.
5. Start it:
   ```sh
    docker compose up --build -d
    curl localhost:8013/healthz
   ```

What `compose.yaml` does:

- Builds the image (`python:3.11-slim` plus ffmpeg, running uvicorn) and loads `.env` into the container. Neither `.env` nor the key file is copied into the image.
- Publishes the service on `127.0.0.1:FALAE_PORT` (default `8013`) only, so it isn't reachable from the internet.
- Joins the external `n8n_default` Docker network, where n8n reaches it at `http://falae:8013`. Create that network or change it in `compose.yaml` if you don't run n8n.
  - In n8n, use a **Header Auth** credential with name `X-API-Key` and your API key as the value.
- Mounts the file at `GOOGLE_APPLICATION_CREDENTIALS` read-only at `/secrets/gcp.json` (your gcloud login file if unset). If the file doesn't exist, the container won't start.
- With `FALAE_STORAGE=local`, writes MP3s to `./output` on the host.
- Polls `/healthz` as a healthcheck and restarts the service unless stopped.

Things to know:

- **Jobs in progress are lost on restart.** They run inside the server process, so `docker compose up --build`, `restart` or a reboot drops any running job, and nothing retries it. Redeploy when no job is running.
- **Logs**: `docker compose logs -f falae`. Each job logs `saved <location> …` or `synthesis failed for <file>`.

### Without Compose

```sh
docker build -t falae .
docker run --rm -p 8013:8013 --env-file .env \
  -e PORT=8013 \
  -v /absolute/path/to/key.json:/secrets/gcp.json:ro \
  -e GOOGLE_APPLICATION_CREDENTIALS=/secrets/gcp.json \
  falae
```

- The `-v` and `-e` pair mounts your credentials file and overrides the host path from `.env`.
- `docker run` doesn't expand `${…}` or strip quotes in `.env`, and `FALAE_PORT` has no effect here. `compose.yaml` handles all of this for you.