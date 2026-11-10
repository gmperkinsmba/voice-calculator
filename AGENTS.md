# Voice Calculator

macOS menu bar calculator: hold a modifier key to speak a calculation, then review the expression and answer. A browser app remains for typed entry.

## Run

```sh
python3 server.py
```

## Test

```sh
node tests/test_calc.js && python3 -m unittest discover -s tests -v
```

Run the tests before committing. There is no separate lint step.

## Layout

- Core code: `server.py`
- Browser UI: `app.js`, `calc.js`, `index.html`, `style.css`
- Mac app wrapper, build and install: `native/`
- Installer and runtime safety checks: `install_security.py`
- Tests: `tests/`
- Docs: `CONTEXT.md`, `LICENSE`, `README.md`, `SECURITY.md`

## Conventions

- `README.md` describes behaviour and limits; `CONTEXT.md` holds the domain terms and rules. Keep both in step with code changes.
- Read `SECURITY.md` before changing request handling, file access, or the installer.
- Demo data, fixtures and examples are made up. Keep them that way.
- Never commit secrets, keys, tokens, or runtime data.
- A behaviour change comes with a test.
