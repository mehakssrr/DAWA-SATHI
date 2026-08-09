## ਮੇਡੋਰਾ · MEDORA · मेडोरा

A voice-based medicine explanation assistant for low-literacy patients, in **Punjabi, Hindi, and English**.

Built for patients who struggle to read prescriptions, dosage schedules, or drug-interaction warnings. Everything can be spoken and heard, not just read — icons and colour carry as much meaning as text.

**Live demo:** 
https://graceful-florentine-9e1893.netlify.app

## Features

- **Voice assistant** — tap the orb and ask things like *"What is paracetamol for?"*, *"Read my schedule"*, or *"Check aspirin and ibuprofen"*, in any of the three languages. Answers are spoken back aloud.
- **Typed fallback** — for devices/browsers without speech recognition support.
- **Icon-first design** — sun/moon time-of-day icons, colour-coded pill dots, large tap targets, and adjustable text size, so the app is usable without relying on reading.
- **Medicine library** — 10 common medicines with spoken explanations of purpose and dosage in all three languages.
- **Interaction checker** — pick two medicines and get a plain-language safe / caution / warning result, spoken aloud.
- **Pill identifier** — match a loose, unlabeled pill by shape and colour.
- **Caregiver alerts** — add a family member's name and phone number; the app automatically detects a missed dose and logs an alert (simulating the SMS a full deployment would send).
- **Persistent, per-user data** — schedule, caregivers, and dose history are saved automatically so they survive a page refresh.
- **Light, high-contrast theme** designed for readability, including for older adults.

## Tech

Single static HTML file — no build step, no backend, no dependencies to install. Uses:
- The browser's **Web Speech API** (`SpeechRecognition` for voice input, `SpeechSynthesis` for voice output)
- Browser **`localStorage`** to save each patient's schedule, caregivers, and dose history on their own device (it automatically uses Claude's Artifact storage API instead when opened inside claude.ai — no setup needed either way)

> This is single-device, single-browser storage — it's not a shared account system. For multiple family members to see the same schedule from different phones, you'd need to add a real backend (e.g. Supabase, Firebase) in place of the `loadState` / `saveState` functions.

## Run locally

No install needed — just open the file:

```bash
git clone https://github.com/<your-username>/dawa-saathi.git
cd dawa-saathi
open index.html   # macOS
# or: xdg-open index.html   (Linux)
# or: start index.html      (Windows)
```

Voice input needs a secure context, so for full functionality serve it over HTTPS (or `localhost`) rather than opening via `file://` — see `DEPLOY.md`.

## Disclaimer

This is an educational demo. It is not a substitute for advice from a doctor or pharmacist. Medicine data, dosages, and interaction warnings included here are simplified examples — always confirm with a qualified professional before deploying for real patient use.

## License

MIT — see [`LICENSE`](./LICENSE).
