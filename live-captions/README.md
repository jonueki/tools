# Live Captions

Shows what people say as very large text, live, in the browser. One static file, no build step, and nothing is saved.

- Listens with the browser's speech recognition (Web Speech API): Safari on iPhone, Chrome on Android or a computer.
- Falls back to a typing box where the browser can't listen.

## Deploy on Vercel

Import this repo as a new project and set **Root Directory** to `live-captions`. Framework preset: Other. No build command.

## Testing

Checked in headless Chrome with simulated speech results in the patterns desktop Chrome, Android and iPhone produce. Not yet tested with a real microphone.
