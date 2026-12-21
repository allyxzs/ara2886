# Contributing to ARA 2886 — Archaeologist · Genealogy

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent.

## Ground rules
- **Local-first:** the agent must keep working from `index.html` with no account, no server, and no network calls. Never add analytics, trackers, or remote fonts/scripts.
- **Heritage ethics:** never encourage unpermitted excavation, metal-detecting on protected sites, or collecting human remains or artefacts. Examples must model recording in situ and reporting finds to local heritage authorities.
- **Privacy:** do not commit real family data, site coordinates of vulnerable locations, or photographs of living people; use invented examples only.
- **i18n parity:** every user-visible string must exist in English, Portuguese (pt-BR), and Spanish — in `index.html`, the READMEs, `docs/guide.md`, and `examples/scenarios.md` where applicable.

## Development
1. Open `index.html` in a modern browser, or serve the folder statically.
2. Make focused changes; keep the single-file architecture and accessible markup.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

The tests verify required files, trilingual markers, the banner, and that no external resources are referenced. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in English, Portuguese, or Spanish.
- Confirm `node tests/run.mjs` passes locally.
- For archaeological content, cite the dating method or source type behind any claim.
- Keep commits small and messages imperative ("Add …", "Fix …", "Document …").

## Reporting issues
Include the browser, selected language, and steps to reproduce. Never paste private family records or sensitive site locations into an issue.
