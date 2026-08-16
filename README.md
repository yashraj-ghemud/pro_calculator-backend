<p align="center">
  <img src="./.github/readme-assets/blueprint.gif" alt="Animated blueprint / system visual for pro_calculator-backend" width="100%" />
</p>

<h1 align="center">pro_calculator-backend</h1>

<p align="center"><strong>Small demo/hackathon voice layer for a web calculator: a static frontend talks to a local Python/FastAPI voice service that performs speech recognition, intent classification and expression normalization.</strong></p>

<p align="center"><code>REPO//SIGNAL</code> · <code>BLUEPRINT / SYSTEM</code> · <code>LOOPING README EXPERIENCE</code></p>

## Live signal

| Lens | Readout |
| --- | --- |
| Portfolio lane | **BLUEPRINT / SYSTEM** |
| Code surface | **13** tracked files observed |
| Primary materials | **Python, JSON, Markdown, Shell** |
| Verification | **0** test-related files observed |

> A structural view of the project machinery. The animated frame above is a lightweight visual signature; the sections below remain the source of truth for implementation details.

## Motion map

`INGEST` → `COMPOSE` → `SHIP`

Trace the repository from inputs and dependencies through its core modules to the delivered surface. Keep configuration explicit, make failure states observable, and add verification around the highest-value paths.

<details open>
<summary><strong>Open the full project dossier</strong></summary>

## Overview
A client-server demo that adds microphone-driven voice control to a calculator web UI. Static frontend files (index.html, script.js, styles.css) communicate with a local FastAPI voice backend (voice_service.py). The backend transcribes audio, maps speech to intents (expression, calculate, clear, backspace, stop, noop), normalizes spoken math into calculator expressions, and supports retraining and hot-reload of the intent model.

## What it does
- Captures audio from a local microphone and transcribes speech (SpeechRecognition, Google Web Speech by default).
- Classifies intent and normalizes phrases into calculator expressions using a lightweight scikit-learn pipeline.
- Streams recognition and intent events to the frontend using Server-Sent Events (SSE).
- Provides a simple trainer UI and scripts to collect corrections and retrain the intent model locally.

## Key capabilities
- Voice intent detection (expression, calculate, clear, backspace, stop, noop).
- Expression normalization from natural speech to calculator-friendly math.
- Streaming SSE endpoint for live recognition/intent updates.
- Manual trainer (manual_trainer.py) to collect/correct transcripts and retrain quickly.
- Scripts to retrain (scripts/retrain_model.py) and run on Unix (scripts/run_unix.sh).
- Config override via config.js; frontend can be hosted independently of the voice backend.
- Backend can start without a microphone and reports microphone errors in status.

## Technology
- Python 3.11+ (project targets 3.11+ in documentation).
- FastAPI + uvicorn for the voice service.
- SpeechRecognition (Google Web Speech API by default) and PyAudio for microphone capture.
- scikit-learn (TfidfVectorizer + LogisticRegression) for the intent model.
- joblib for model persistence.
- Vanilla JS/HTML/CSS frontend.

Supported/required Python packages (requirements.txt):
- fastapi==0.115.0
- uvicorn[standard]==0.30.6
- SpeechRecognition==3.10.4
- PyAudio==0.2.14
- scikit-learn==1.5.2
- joblib==1.4.2

## Repository structure
Top-level items:
- README.md (this file)
- deploy/ (sample systemd + nginx configs referenced in docs)
- ml/ (intent classifier, training data and saved pairs)
  - ml/intent_classifier.py
  - ml/data/voice_intent_dataset.json
  - ml/data/voice_expression_pairs.json
- requirements.txt
- scripts/
  - scripts/retrain_model.py
  - scripts/run_unix.sh
- manual_trainer.py
- voice_service.py (FastAPI app; note: supplied excerpt appears truncated in the repository snapshot)

Files referenced in the docs: index.html, script.js, styles.css, manifest.webmanifest (frontend static files).

## Getting started
Local demo steps documented in the repository (excerpted here as provided):

1. Create a virtual environment and install dependencies:
   - Example (PowerShell):
     python -m venv .venv
     . .venv/Scripts/Activate.ps1
     pip install -r requirements.txt

2. Train or refresh the intent model:
   - Example:
     python -c "from ml.intent_classifier import IntentClassifier; IntentClassifier().retrain()"

3. Run the voice service:
   - Example:
     uvicorn voice_service:app --host 127.0.0.1 --port 8000

4. Open the calculator frontend (any static server) and point it at the backend:
   - Default VOICE_API_BASE is http://127.0.0.1:8000 (in script.js).
   - Alternatively add config.js to override (see Configuration below).

For retraining and trainer UI:
- Run manual_trainer.py to collect/correct examples.
- After retraining, hot-reload the running backend with a POST to /voice/reload-model (example shown in the docs).

If you need to inspect deployment samples, the repository includes deploy/systemd/procalc-voice.service and deploy/nginx.conf.sample referenced in the docs.

## Configuration
- Frontend-to-backend base URL: edit the VOICE_API_BASE constant in script.js, or provide a config.js with:
  window.PROCALC_VOICE_API_BASE = "https://your-domain";
  and include config.js before script.js in index.html.
- Backend endpoints documented in the repository:
  - /voice/start
  - /voice/stop
  - /voice/stream (SSE)
  - /voice/reload-model

## Development and quality notes
- There are no unit tests or CI workflows present in the repository snapshot.
- No Dockerfile or container configuration is included.
- The repository snapshot does not contain a prebuilt model artifact (intent_model.joblib) — the docs show retraining locally instead.
- The provided voice_service.py appears truncated in the repository snapshot; verify the full module before relying on the routing/middleware behavior.
- Useful places to inspect code and configuration:
  - ml/intent_classifier.py (training, prediction, normalization logic)
  - ml/data/ (dataset and saved transcript↔expression pairs)
  - scripts/ (retraining and run helpers)
  - voice_service.py (FastAPI app and SSE/control endpoints)
  - deploy/ (sample systemd and nginx configuration)

If you plan to contribute, start by running the retrain command and inspecting ml/intent_classifier.py and the trainer script to understand the model and data flow.

## Safety and responsible use
Relevant security and privacy considerations present in this codebase:
- The default SpeechRecognition backend uses Google Web Speech, which sends audio to external Google servers. This is a privacy risk for demos handling sensitive audio.
- The model is persisted with joblib (pickle-based). Loading joblib files can execute arbitrary code if the model file has been tampered with — do not load untrusted model files on production hosts.
- Control endpoints such as /voice/reload-model are not documented as authenticated in the repository; exposing the backend publicly without access controls may allow abuse.
- PyAudio and SpeechRecognition require native system libraries; installation and runtime failures can lead contributors to use elevated privileges or insecure workarounds.
- The docs suggest using Nginx as a reverse proxy but do not enforce TLS; ensure transport security (TLS) and appropriate network-level protections when exposing the service.

## Contributing
- The repository contains scripts and a manual trainer for local iteration:
  - retrain via python -c "from ml.intent_classifier import IntentClassifier; IntentClassifier().retrain()"
  - use manual_trainer.py to collect/correct examples interactively.
- To inspect runtime behavior, start the FastAPI app with uvicorn as documented and review voice_service.py and ml/intent_classifier.py to understand endpoints and model behavior.
- The README and deploy/ directory include example systemd and nginx configuration to help reproduce a demo setup on a machine with a microphone.

Note: there is no CONTRIBUTING.md or formal contribution process in the snapshot — open issues/PRs on GitHub per repository conventions if you want to propose changes.

## License
No license file was present in the repository snapshot; the project does not declare a license in the provided evidence.

</details>

---

<p align="center"><sub>README motion system · visual layer by RepoSignal · implementation details remain project-specific</sub></p>
