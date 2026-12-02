# Cyril Annoh — Portfolio

**Live site:** https://cyril-portfolio-one.vercel.app

A React/Vite personal portfolio that helps both recruiters and engineers understand my projects.

## What changed (December 2026)
- Visitors land directly on the work (no mandatory introduction popup).
- The homepage now features **PathPilot**, **QueueFlow**, and **CyrilHQ**, with clear problem/solution descriptions.
- Each project has relevant proof, demos, architecture links, and source code.
- **Recruiter Mode** offers a concise summary without hiding the normal site.
- The résumé is current and available as an accessible, printable HTML page at `/resume.html`.
- Project architecture experiences at `/projects/pathpilot` and `/projects/cyrilhq` remain interactive.

### Current résumé
The web résumé reflects the December 2026 general SWE résumé (same project order and information).
It can be printed or saved to PDF in a browser. This repository **does not yet host a static PDF file**; don't point buttons to a missing `/resume.pdf`.

## Local development
```bash
npm ci
npm run dev
npm run build
```

## Deploy
Import the repository into Vercel as a Vite app, with build command `npm run build` and output `dist`. Production deployment depends on the repository's Vercel integration.

## Notes on accuracy
- QueueFlow is an **in-progress learning project**; do not describe it as production deployed.
- The simulators are illustrations; they do not call real databases or live AI services.
- Any latency measurements shown reflect observed project measurements, not a formal benchmark.
- The portfolio references **Early Career Radar** as a linked live platform, not as proof that the entire product was built by Cyril.
