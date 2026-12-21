# Container Gardening Watering Calculator · ARA 3476

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estimates watering for containers: litres per week, per plant and across the season.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Estimates watering for containers: litres per week, per plant and across the season. The demo is offline and deterministic: same input, same output, every time.

- Water deeply and less often beats a daily sprinkle for most beds.
- Rain offset is a guess: check the soil with a finger before skipping.
- Mulch is stored water; cover bare soil whenever you can.
- Morning watering loses less to evaporation than midday.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:34760> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Plants / pots** = `16.0`
- **Litres per plant per week** = `2.5`
- **Weeks** = `8.0`
- **Rain offset (%)** = `10.0`

Outputs:

- **Total litres**: `288.0`
- **Litres per week**: `36.0`
- **Litres per plant (season)**: `18.0`
- **Average litres per day**: `5.14`

```console
$ ./bin/ara3476 demo
Container Gardening Watering Calculator
{"agent": "ara3476", "name": "Container Gardening Watering Calculator", "inputs": [16.0, 2.5, 8.0, 10.0], "result": [288.0, 36.0, 18.0, 5.14]}
$ ./bin/ara3476 calculate 16.0 2.5 8.0 10.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3476","port":34760}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not professional agronomy: spacing, water and dates are starting estimates for a home garden. Soil, climate, cultivar and pests change everything - observe your plants, follow the seed packet and local guidance, and adjust. Nothing here replaces an agronomist for commercial growing.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
