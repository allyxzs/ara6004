# My Neighborhood Guide · ARA 6004

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6004/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6004/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="My Neighborhood Guide logo">

**Guide to neighborhood history and memory.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Guide to neighborhood history and memory. The demo is offline and deterministic: same input, same output, every time.

- Teach the first safe step, not the whole manual: beginners learn by doing one routine well, with the guide open and professional help named for decisions that need it.
- A neighborhood is learned on foot: landmarks, corners and shortcuts become a personal map no app can draw for you.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline. For health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60040> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (neighborhood landmarks)** = `52.0`
- **Topics already covered** = `13.0`
- **Topics per week** = `1.0`
- **Weeks of study** = `6.0`

Outputs:

- **Topics left**: `39.0`
- **Needed per week**: `6.5`
- **Projected covered**: `19.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6004 demo
My Neighborhood Guide
{"agent": "ara6004", "name": "My Neighborhood Guide", "inputs": [52.0, 13.0, 1.0, 6.0], "result": [39.0, 6.5, 19.0, 25.0]}
$ ./bin/ara6004 calculate 52.0 13.0 1.0 6.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6004","port":60040}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. A neighborhood is learned on foot: landmarks, corners and shortcuts become a personal map no app can draw for you.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
