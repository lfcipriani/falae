# AGENTS.md

falae turns a Markdown article into one narrated MP3 using Google Cloud Text-to-Speech (Chirp 3 HD), served by a FastAPI app and a CLI.

- Read [ARCHITECTURE.md](ARCHITECTURE.md) before changing the pipeline, storage, auth or webhook: it holds the design decisions and why alternatives were rejected.
- [README.md](README.md) is the guide for people running falae as a service: API fields, environment variables, setup and deployment.

## Working on the code

- Set up with `python3 -m venv .venv && source .venv/bin/activate && pip install -e '.[dev]'`, then run `pytest`.
- Tests run offline: they use the fake `Synthesizer` and injected fake GCS and Dropbox clients, and ignore `.env`. New tests follow the same pattern, so the suite never needs credentials or network access.
- `./falae_cli.py --dry-run` prints the chunks a real run would send to Google, which is the cheap way to check rendering changes. Real synthesis is billed per character, including every SSML tag.
- `.env` and Google key files hold secrets: they stay out of git and out of the Docker image.

## Keeping the docs current

Each fact lives in one file:

- A change to request fields, responses, environment variables, setup or deployment updates README.md.
- A change to how the pipeline works, or a new design decision, updates ARCHITECTURE.md with the current design only. Replace superseded decisions rather than keeping a history; git holds the history.
- A new environment variable also goes in `.env.sample`, with a comment.
- Write examples in English.
- When Google changes the [Chirp 3 HD](https://docs.cloud.google.com/text-to-speech/docs/chirp3-hd) language or voice lists, update `LANGUAGES` and `VOICES` in `falae/languages.py` by hand.
