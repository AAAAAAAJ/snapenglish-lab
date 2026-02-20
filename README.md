# SnapEnglish Lab

Upload or paste English screenshots to get:
- sentence translation (EN -> ZH)
- grammar tips
- vocabulary extraction
- spaced repetition review (SRS)
- browser text-to-speech pronunciation

## Quick Start

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env
# fill OPENAI_API_KEY (or DOUBAO_API_KEY)
.venv/bin/python app.py
```

Open: `http://127.0.0.1:5050`

## Environment

```bash
OPENAI_API_KEY=your_key
OPENAI_BASE_URL=https://ark.cn-beijing.volces.com/api/v3
OPENAI_MODEL=doubao-seed-2-0-pro-260215
```

The app also supports fallback env vars:
- `DOUBAO_API_KEY`
- `DOUBAO_BASE_URL`
- `DOUBAO_MODEL`
