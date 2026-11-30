# Bolo — Voice-first consumer reviews

A small, working prototype for the Wispr Flow Build for Bharat Round 2. The primary user action is speaking a product review.

## Run locally

Requirements: Docker and Docker Compose.

```bash
docker compose up --build
```

Open http://localhost:8080 and allow microphone access. Use a recent Chromium-based browser (for example, Chrome). Select a language, enter a product name, tap the microphone, speak, stop, edit the transcript if needed, and publish.

## No secrets required

The app starts without a `.env` file or API keys. `.env.example` lists a placeholder for a possible future integration. Do not commit real API keys.

## What works in this prototype

- Voice input through the browser Web Speech API where supported.
- Language selection for several Indian language locales (actual browser/provider support varies).
- Editable speech transcript.
- Product review publishing and local persistence in the browser.
- Simple rule-based highlighting of positive experiences and drawbacks.
- Sample review so the interface is explorable immediately.

## Limitations

This is a prototype, not a production review platform. Speech recognition availability, language coverage and accuracy depend on the browser and its speech service. Reviews are stored locally in the browser and are not shared across devices or users. There is no account system, server database, independent purchase verification or automated fraud detection yet. The pros/cons labels are heuristic, not AI-verified.

## Architecture

Static HTML/CSS/JavaScript served by Nginx in Docker. Browser speech recognition avoids requiring a server-side voice API key for the demo.
