# Clinic Voice Assistant (Prototype)

A mobile-first, voice-first frontend prototype for patients and caregivers in India. It demonstrates one end-to-end non-emergency clinic discovery and simulated appointment flow in Hindi, English, and Hinglish.

> **Prototype only:** clinic names, distances, fees, and slots are sample data. No real clinic is contacted, no appointment is created, and no SMS/WhatsApp message is sent. This is not medical advice.

## What it does

- Lets a user choose Hindi (`hi-IN`), English (`en-IN`), or Hinglish (Hindi recognition with an English voice) by tapping a large language button or saying the language name.
- Guides the user one question at a time through visit reason, age group, area/PIN, preferred day/time, and nearest/lowest-price preference.
- Supports tap chips and typed answers as a fallback to voice.
- Shows a running assistant/user transcript, interim speech text, voice status, and Undo last answer.
- Ranks up to three of five clearly labelled SAMPLE clinics using appointment-time match, preference, and paediatric-friendly priority for child requests.
- Requires an explicit final “yes” before displaying a simulated booking code and simulated SMS/WhatsApp text.
- Stops the flow on emergency keywords and displays a `tel:112` link.

## Technology stack

- **HTML5** — page structure and accessible controls.
- **CSS3** — responsive mobile-first layout, high-contrast states, and light/dark mode via `prefers-color-scheme`.
- **Vanilla JavaScript (ES6+)** — the single in-memory state machine, parsers, sample data, ranking, and history stack.
- **Browser Web Speech API** — `SpeechRecognition` / `webkitSpeechRecognition` for speech input and `speechSynthesis` for spoken prompts.
- **Docker Compose + Nginx Alpine** — serves the static page on port `8080`.

There is no backend, database, build step, npm install, login, external script/font, API key, or environment variable.

## How to run

Requirements: Docker Engine and the Docker Compose plugin.

```bash
git clone <your-repository-url>
cd clinic-voice-assistant
docker compose up --build
```

Open **http://localhost:8080**. To stop it, press `Ctrl+C`, then optionally run:

```bash
docker compose down
```

No environment variables or secrets are required. To deploy, push these files to GitHub. A host that supports Docker Compose can run the same command. For static hosting, `index.html` can also be served directly, but Docker-based deployment is the tested target.

## Supported browsers

- **Best:** current Google Chrome or Microsoft Edge on Android and desktop, where the browser exposes the Web Speech API.
- **Safari / Firefox:** speech recognition support varies and may be unavailable. The typed input and tap options remain available.
- Microphone access usually requires a secure context (`localhost` is treated as secure by modern browsers) and explicit browser permission.
- Speech recognition may use the browser/vendor's speech service and may require an internet connection even though this app has no external app dependencies.

## Voice flow

1. Choose Hindi, English, or Hinglish by tapping a language button, or press the microphone button and say “Hindi”, “English”, or “Hinglish”.
2. State the reason for the visit (or tap Fever, Cough/cold, Stomach pain, or Check-up).
3. Choose child, adult, or senior; age numbers are interpreted as under 13 = child and 60+ = senior. Skip is allowed.
4. Say or type an area or six-digit PIN. Sample area chips are provided.
5. Optionally choose today/tomorrow and morning/afternoon/evening, or skip.
6. Optionally choose nearest or lowest price, or skip.
7. Review the search summary and answer yes/no.
8. Review up to three SAMPLE clinic cards and choose by voice (first/second/third, Hindi/Roman-Hindi ordinals, number, or clinic name) or tap.
9. Review the selected sample slot and fee. Only an explicit final yes displays a simulated confirmation and code.

The transcript shows assistant messages, user messages, and live interim voice text. “Undo last answer”, Cancel, and Restart are always available. After three unclear responses, automatic retries pause and the user can continue by tapping or typing.

## Safety rules

- This prototype does not diagnose, triage, prescribe medicines, or recommend treatment.
- It does not make real bookings or send messages.
- A configured emergency keyword list checks typed text, voice interim/final text, and option/chip values. When a match is detected, the app stops the flow, speaks and displays an emergency warning, links to `tel:112`, and requires Restart before another search.
- If an emergency may be happening, call **112** or go to the nearest emergency department. Do not rely on this prototype for emergency detection; keyword matching can miss emergencies or flag a phrase out of context.
- Clinic details and availability are illustrative sample data, not live listings or verified providers.

## Limitations

- Speech recognition quality, available voices, and microphone permissions depend on the browser, device, locale, and vendor speech service.
- Hinglish uses the `hi-IN` recognizer and `en-IN` speech voice; mixed-language recognition can vary by device.
- Speech recognition may require internet access even though the app itself loads as a static page.
- Area text is not geocoded. The five sample clinics are not filtered by real distance or actual area coverage.
- No backend, database, accounts, real appointment inventory, SMS, WhatsApp, maps, or clinic integrations are included.
- The emergency phrase list is a simple prototype guard and is not a substitute for emergency services.

## 3-minute demo video script

**0:00–0:20 — Intro and language choice**  
Show the app at `http://localhost:8080`, point out the PROTOTYPE badge and sample-data disclaimer. Tap English and press “Talk to find a clinic”. Show the greeting and listening indicator.

**0:20–0:55 — Live voice happy path**  
Say: “My child has a fever”. Answer “child”, “Hanamkonda 506001”, “today evening”, then “skip”. Confirm the summary with “yes”. Show the three SAMPLE clinic cards and the spoken clinic summaries. Say “first”.

**0:55–1:15 — Noisy / unclear retry**  
During a fresh search, give an unclear or empty response. Show the “Sorry, I didn't catch that” prompt and slower retry. Repeat unclear input three times and show that automatic listening pauses while tap chips and typing remain available.

**1:15–1:45 — Hinglish typed run**  
Restart, choose Hinglish, and type a short sequence such as “Fever”, “bachcha”, “Hanamkonda 506001”, “aaj shaam”, “skip”, “haan”. Show the review, sample results, selection, and final confirmation prompt.

**1:45–2:15 — Emergency stop**  
Restart a search and type “chest pain”. Show the red emergency alert, the tappable `tel:112` action, and that the booking controls are blocked until Restart.

**2:15–2:45 — Simulated confirmation and safety**  
Complete a non-emergency run, choose a sample clinic, and say/tap yes only at the final permission question. Show the generated prototype code and the box labelled “Simulated SMS / WhatsApp (prototype action, nothing sent)”. Emphasize that no appointment or message is actually sent.

**2:45–3:00 — Wrap-up**  
Show the mobile layout and dark mode briefly. Close by naming the stack: HTML, CSS, vanilla JavaScript, Web Speech API, Docker Compose, and Nginx. Reiterate that no backend, database, or API key is needed.

## Repository files

```text
.
├── index.html
├── Dockerfile
├── docker-compose.yml
├── README.md
├── .gitignore
└── docs/
    └── architecture.md
```
