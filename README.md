# Medical Protocol

Clinical UI component registry for [v0.dev](https://v0.dev). Doctors describe what they need in clinical language, v0 assembles components into working apps. All patient data stays in the browser.

## How to use

1. Go to [v0.dev](https://v0.dev)
2. Describe what you need, referencing the protocol:
   > Use the medical protocol at https://medical-protocol.vercel.app/medical-protocol/protocol.md — I need a vital signs monitor for my clinic.
3. Preview the result, then deploy with one click

## Available Components

| Component | Description |
|-----------|-------------|
| **vital-signs** | Blood pressure, heart rate, respiratory rate, temperature, SpO2 with alerts |
| **clinical-notes** | Encounter note editor with highlighting, evolutions, and references |
| **acid-base** | ABG analyzer — disorder detection, compensation, anion gap |
| **bmi-calculator** | BMI with imperial/metric toggle and category badges |
| **water-balance** | Fluid I/O tracker with insensible loss and net balance |
| **telemonitoring** | Pulse oximetry with animated heartbeat, BPM and SpO2 |
| **timeline** | Scrollable clinical timeline with duration badges |

## Development

```bash
npm test                              # Run all ~246 unit tests (Vitest)
npm run test:watch                    # Watch mode
npx vitest run tests/vital-signs/     # Run a single test directory
```

Tests cover clinical logic only (validations, calculations, classifications) — not UI rendering.

## Deployment

Deployed to Vercel. Static files served from `public/` with CORS headers and 1-hour caching.

## Structure

- `public/medical-protocol/components/` — TSX source files
- `public/medical-protocol/r/` — v0 registry JSON files
- `public/medical-protocol/components/manifest.json` — component registry
- `public/medical-protocol/workflows/` — clinical workflow documentation
- `tests/` — Vitest unit tests for clinical logic
