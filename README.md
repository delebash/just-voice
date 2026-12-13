# JustVoice

JustVoice is a desktop studio for audiobook narration and voice production. Import a manuscript,
cast the characters, direct each line, and export finished audio. It also handles game dialogue,
podcast scripts, and dictation.

[Website](https://delebash.github.io/justvoice-website/) · [Download](https://github.com/delebash/just-voice/releases/latest) · [User guide](https://delebash.github.io/justvoice-website/docs/getting-started/)

## What you can do

- Import a JustWrite book, EPUB, DOCX, Markdown, or plain text. Review who says each line, audition the cast, and export an M4B or chapter WAVs.
- Audition built-in voices, clone or design voices with supported models, and save reusable personas and pronunciation lexicons.
- Import a game dialogue spreadsheet and export individual WAVs with stable line IDs, or record and transcribe from Captures.
- Run speech and transcription locally or connect a supported provider. Use the desktop window or run the same studio in a browser from the headless server.

## Development

Use Node.js 24 and npm. Check out [just-core](https://github.com/delebash/just-core) beside this repo
and install dependencies in its `packages/core` and `packages/ui` directories.

```sh
npm install
npm --prefix src-electron install
npm run dev
```

`npm run build` builds the desktop installer. `npm run server` starts the headless server.
See the [developer docs](docs/dev/README.md) for the architecture, local speech runtime setup, and checks.
