# Math Tree

**▶ Live demo:** https://math-tree-tool.pages.dev/
**▶ English-only version:** https://math-tree-en.pages.dev/

> A Christmas tree decorated with the most beautiful formulas in mathematics.

Math Tree is an interactive Christmas tree whose ornaments are famous mathematical formulas — Euler's identity, the Gaussian integral, the Basel problem, Ramanujan's series for 1/π, the quadratic formula, epsilon-delta limits and more. Snow falls, the tree glows, and each formula ornament can be explored up close. The project ships in Persian and English: the main site detects your browser language and offers an FA | EN switch at the top, and a separate English-only version is deployed as well.

## Features

- Interactive tree with formula ornaments: Euler's identity, Gaussian integral, Basel problem, Ramanujan series, quadratic formula, Fourier transform, Euler characteristic and epsilon-delta limits
- Falling snow and glowing lights; click an ornament to explore its formula up close
- Bilingual: Persian (`fa.html`) and English (`en.html`) with an FA | EN switch at the top
- The home page auto-detects the visitor's browser language and redirects to the right version
- A separate English-only deployment with no language switch

## How to use

1. Open the live demo — it loads in your browser's language automatically.
2. Use the FA | EN switch at the top to change language at any time.
3. Click the formula ornaments on the tree to explore each one up close.

## Run locally

No build step and no dependencies. Clone the repository and open `index.html` in any modern browser:

```bash
git clone <this-repo-url>
cd <repo-folder>
# then simply open index.html, or serve it:
python3 -m http.server 8000
# visit http://localhost:8000
```

## Tech

Vanilla HTML, CSS and JavaScript in a single self-contained file. Everything runs fully client-side in the browser — there is no backend, no account and no tracking, and your files never leave your device.

## License

MIT — free to use, modify and share.
