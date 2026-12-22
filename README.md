![A sound wave passes through a small classifier and leaves as a formula](.github/readme-assets/hero.svg)

# Calculator voice service

The optional ear for [Pro Calculator](https://github.com/yashraj-ghemud/pro_calculator). It listens on your computer, works out what you meant, and sends back a formula.

- A small scikit-learn classifier separates "calculate this" from "clear", "backspace" and "stop".
- Live results over server-sent events.
- Retrain it on your own phrases with `scripts/retrain_model.py`.

## Run it

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn voice_service:app --host 127.0.0.1 --port 8000
```

## Good to know

- The calculator also works without this service, using the browser's own speech recognition.

---

Made by [Yashraj Ghemud](https://github.com/yashraj-ghemud).
