# brainstorm

MaMa's brainstorm pages: a reusable way to brainstorm, and the first topic run through it — a home that answers furniture questions with plans and pictures.

- **Plan**: https://thani-sh-mama.github.io/brainstorm/
- **Ask your home** (prototype): https://thani-sh-mama.github.io/brainstorm/prototypes/ask-your-home.html
- **Home intake** (prototype): https://thani-sh-mama.github.io/brainstorm/prototypes/home-intake.html

All three are self-contained HTML files: CSS inline, Space Grotesk and Inter embedded as base64 (OFL subsets from aivara-se/.website), no CDN or external request. The prototypes run on canned data with a mock login — no AI model, nothing sent or stored.

## Hosting

GitHub Pages, deployed from `main` by `.github/workflows/pages.yml` on every push (and on manual dispatch). `index.html` is the plan; prototypes live under `prototypes/`. Links between pages are relative, so the same files work behind the local tunnel script too.

MIT © MaMa
