# wawa-code

A coding agent built from scratch.
<img width="1919" height="797" alt="image" src="https://github.com/user-attachments/assets/44fec3d9-5343-42fc-8060-159ce104b59f" />

## Install

```sh

pip install -e .
```

## Configure

Copy `.env.example` to `.env` and set at least `API_KEY` and `MODEL`:

```sh
API_KEY=...
BASE_URL=https://openrouter.ai/api/v1
MODEL=...
```

Settings are read from the environment, then `./.env`, then `~/.wawa-code/env`.

## Run

```sh
wawa-code            # or: python -m wawa_code
wawa-code --resume   # continue the last session
wawa-code --debug    # show late injections and raw model responses
```

Type a prompt to start a turn, or use a slash command:

| Command | Description |
| --- | --- |
| `/rewind` | jump back to an earlier point in the chat |
| `/sessions` | open a past chat |
| `/compact` | summarise history to free up context |
