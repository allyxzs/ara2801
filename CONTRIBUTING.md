# Contributing to ARA 2801 — Archaeologist · Civilizations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Ground rules
- **Local-first:** `index.html` works offline from the filesystem. No network calls, accounts, tracking, or external assets; data stays in `localStorage`.
- **i18n parity:** every string, fact, quiz question, item, and term exists in EN, PT, and ES; keep the three READMEs in sync.
- **Archaeological rigor:** distinguish observation from inference, state dating methods and their error ranges, respect context and provenance, and never encourage looting, unlicensed excavation, or trade in unprovenanced antiquities.
- **Accessibility:** viewport meta, semantic landmarks, keyboard focus, readable contrast.

## Development
1. Open `index.html` directly; no build step.
2. Edit content/UI in that single file, keeping the data block structure the tests expect.
3. Run before every commit:

```sh
node tests/run.mjs
```

CI runs the same command on push and pull requests. It checks viewport, tool hooks, `localStorage`, EN/PT/ES coverage, no network APIs, required files, and data shape.

## Pull requests
One focused change per PR; add new facts/items/terms in all three languages; update `docs/guide.md`, `examples/scenarios.md`, and `CHANGELOG.md` when behavior changes.

## Português (resumo)
Local-first, paridade EN/PT/ES, rigor arqueológico (contexto, proveniência, métodos de datação) e `node tests/run.mjs` antes de enviar.

## Español (resumen)
Local-first, paridad EN/PT/ES, rigor arqueológico (contexto, procedencia, métodos de datación) y `node tests/run.mjs` antes de enviar.
