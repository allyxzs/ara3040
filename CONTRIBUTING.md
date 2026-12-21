# Contributing to ARA 3040 — Dreamer · Portals

Thank you for helping improve this local-first, trilingual (EN/PT/ES) dreams and fantasy agent.

## Ground rules
- **Local-first:** the agent must keep working from `index.html` without an account, server, or network connection after first load. Do not add trackers, remote fonts, or APIs that receive user dream notes.
- **i18n parity:** every user-facing string, fact, and quiz item must exist in English, Portuguese (pt-BR), and Spanish (es) with the same meaning. A change that adds a label in one language must add it in all three, and `README.md`, `README.pt-BR.md`, and `README.es.md` should stay in sync.
- **Role fidelity:** ARA 3040 is the Dreamer in the Portals theme. New prompts should treat portals as dream thresholds (doors, mirrors, stairs, windows) rather than generic fantasy scenery.
- **Privacy:** never commit real dream journals, personal data, or exported favorites. Use invented examples, as in `examples/scenarios.md`.

## Development
1. Clone the repository and open `index.html` in a browser, or serve the folder with any static file server.
2. Make focused changes: one feature or fix per commit, with a clear message such as `Add Portuguese quiz labels`.
3. Test in all three languages, including the language switcher, searchable facts, the 3-question quiz, local favorites, and offline reload.

## Tests
Run the test suite before opening a pull request:

```bash
node tests/run.mjs
```

The same command runs in CI (`.github/workflows/ci.yml`) on every push and pull request with Node 20. Do not merge a change that makes it fail; if a test is wrong, explain why in the pull request and update the test in the same change.

## Pull requests
Describe what changed, which languages were touched, and how you tested. Screenshots are welcome for interface changes. Keep generated files, editor backups, and local exports out of the commit (see `.gitignore`).

## Português
Contribuições devem preservar o uso local-first, a paridade trilíngue EN/PT/ES e a identidade do Dreamer no tema Portals. Antes de abrir um pull request, execute `node tests/run.mjs`, teste os três idiomas e nunca inclua diários de sonhos reais ou dados pessoais.

## Español
Las contribuciones deben preservar el uso local-first, la paridad trilingüe EN/PT/ES y la identidad del Dreamer en el tema Portals. Antes de abrir un pull request, ejecuta `node tests/run.mjs`, prueba los tres idiomas y nunca incluyas diarios de sueños reales ni datos personales.
