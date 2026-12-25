# APAC Regulations

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/jamesbuckett/regulatory-apac-regulations?style=social)](https://github.com/jamesbuckett/regulatory-apac-regulations/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/jamesbuckett/regulatory-apac-regulations)](https://github.com/jamesbuckett/regulatory-apac-regulations/commits)
[![Open issues](https://img.shields.io/github/issues/jamesbuckett/regulatory-apac-regulations)](https://github.com/jamesbuckett/regulatory-apac-regulations/issues)

> FinTech architecture constraints across 10 APAC markets — data, cloud, cyber.

## About

Documents the technology architecture constraints imposed by financial-services regulators across 10 APAC jurisdictions. Covers 12 dimensions per market — data localisation, system localisation, legal-entity segregation, cross-border flow, cloud, cyber resilience, and more — with dated claims and the primary sources listed per market. One further section covers the European Union, limited to banks supervised by the European Central Bank, as a comparator from outside APAC; it is not counted among the ten. Targets solutions architects, security architects, and technology-risk leads sizing up regional constraints during workload placement and platform design. Ships as static HTML with no framework and no build step: `index.html` is the brief and `presentation.html` is a slide deck derived from it.

## Usage

The brief is a static HTML file. Open it directly:

```bash
xdg-open index.html        # Linux
open index.html            # macOS
```

Or visit the live deployment: <https://regulatory-apac-regulations.vercel.app/>

The slide deck is at <https://regulatory-apac-regulations.vercel.app/presentation.html>.

![APAC Regulations brief — masthead, hero stats, severity heat map, and the start of the Indonesia jurisdiction.](./preview.png)

## Project Structure

```
.
├── index.html        # The brief — open to read the document
├── presentation.html # Slide deck derived from index.html
├── preview.png       # Hero screenshot
├── favicon.svg       # The site icon: the Lucide landmark icon on the accent colour
├── favicon.ico       # The same icon at 32 px, for browsers that ask for /favicon.ico
├── VERIFICATION.md   # Record of the December 2026 source check
├── CLAUDE.md         # Project instructions for Claude Code
├── screenshot.mjs    # Local Playwright helper (gitignored)
├── screenshots/      # Generated PNGs (gitignored)
├── LICENSE           # MIT
└── README.md
```

## Contributing

Issues and pull requests welcome. Please open an issue first to discuss substantial changes.

## License

[MIT](LICENSE) © 2026 James Buckett
