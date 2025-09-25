# AI Interviewer (Client-side)

A minimal, dark-themed web app that interviews you with 10 questions, records video/audio, transcribes your speech in real-time, and gives AI feedback after each answer. At the end, it shows a brief summary.

## Features
- Camera/mic preview via `navigator.mediaDevices.getUserMedia()`
- Real-time transcription via Web Speech API (best in Chrome)
- 10-question interview flow with controls
- Optional AI feedback using OpenAI Chat Completions API
- Final summary of strengths/areas to improve
- Tailwind (CDN) minimal dark UI

## Quick Start
1. Open `index.html` in a modern browser (prefer Chrome).
2. Allow camera and microphone permissions.
3. Click Settings to paste your OpenAI API key (optional).
4. Click Start Interview.

No build step required.

## Notes
- API key is stored in `localStorage` and sent directly from the browser to OpenAI. For production, use a proxy.
- If Web Speech API is unsupported, you’ll see a warning and live transcription may not work.

## Customize Questions
Edit `questions.js` and modify `window.DEFAULT_QUESTIONS`.

## Tech Stack
- HTML + Tailwind via CDN
- Vanilla JavaScript
- Web Speech API
- OpenAI Chat Completions API

## License
MIT
