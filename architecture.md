# Architecture note

## Shape

This is a static, single-page frontend. Nginx serves `index.html`; there is no application server, database, account system, external script, font, or third-party API.

```text
Browser
  ├── HTML + CSS (accessible, responsive interface)
  ├── Vanilla JavaScript state machine
  │     ├── conversation + undo history
  │     ├── input parsing and emergency keyword guard
  │     ├── five local sample clinic records
  │     └── simulated appointment confirmation
  └── Browser Web Speech API
        ├── SpeechRecognition / webkitSpeechRecognition
        └── speechSynthesis

Docker Compose -> nginx:alpine -> /usr/share/nginx/html/index.html
```

## State machine

`language -> reason -> age -> area -> time -> preference -> review -> clinic_pick -> booking_confirm -> success`

An emergency keyword from typed, interim voice, final voice, or chip input diverts immediately to `emergency`. The emergency screen locks the booking flow until Restart is pressed. Cancel returns to a stopped state; Restart begins again. Accepted answers are pushed onto a small in-memory history stack for Undo.

## Data and ranking

Five clinic records are hard-coded in the page and explicitly labelled SAMPLE. Each has a distance, fee, paediatric flag, and two illustrative appointment slots. Search ranking prioritizes paediatric-friendly listings for a child, then slot match, then nearest/lowest-price preference. No network request is made and the location is not geocoded.

## Privacy and safety

No personal data is logged or sent to a server. Session data is held in page memory and is discarded on refresh. The emergency keyword guard is a basic prototype safeguard, not a medical triage system. It directs possible emergencies to India's 112 emergency number and blocks the clinic flow until the user restarts.
