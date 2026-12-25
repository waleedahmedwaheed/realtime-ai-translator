# Realtime AI Translator

Realtime translation starter for speech or text across languages with streaming partial results.

Live translation is a high-demand pattern for support, travel, education, and accessibility products.

## Features

- Text translation CLI
- Language pair config
- Streaming partials (planned)
- Optional speech-to-text front end

## Project layout

```text
src/
  translate.py   # translation entrypoint
requirements.txt
```

## Quick start

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python -m src.translate --text "Good morning" --to ur
```

## Flow

```text
Speech/text -> detect language -> translate -> optional TTS playback
```

## Roadmap

- [ ] Streaming websocket server
- [ ] Speech input / output
- [ ] Glossary for domain terms
- [ ] Conversation history pane

## License

MIT
