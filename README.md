# Kisan Awaaz — Voice-First AI Assistant for Farmers

Responsive student prototype for a multilingual, voice-first farming information assistant.

## Features
- English/Tamil heading toggle
- Browser speech-to-text where supported and spoken responses
- Rule-based demo answers for crop, irrigation, leaf symptoms and fertilizer questions
- Crop/soil snapshot form
- Illustrative weather dashboard (not live data)
- Crop photo preview (no automated diagnosis)
- Safety notes directing users to soil-test recommendations and local agricultural experts

## Run locally
Open `index.html` in a modern browser. For voice input, use Chrome and allow microphone access. Browser speech recognition may require internet and may not be supported on all devices.

## Run with Docker
`docker compose up --build` then open http://localhost:8080

## Limitations
This is a front-end demo, not a production agricultural advisory system. It has no live weather/GPS, AI model, verified agricultural database, disease detection, backend, or officer directory. Weather is illustrative. Crop guidance is general and must not be treated as a prescription. Confirm fertilizer/pesticide decisions and quantities with soil-test recommendations and qualified local agriculture officials/KVK.

## Next steps
1. Add a verified region-specific agricultural knowledge base.
2. Integrate weather API and location consent.
3. Add secure backend and privacy controls.
4. Add expert-validated image screening.
5. Add a verified KVK/agriculture officer directory.
6. Test local Tamil speech and low-connectivity use.

Suggested repository description: Multilingual voice-first farmer assistant prototype for accessible crop, soil and weather guidance.