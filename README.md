<div align="center">

<img src="./docs/assets/nexa.svg" alt="Nexa" width="240" />

# Nexa Website

[![Latest Git tag](https://img.shields.io/github/v/tag/nexa-suite/website?sort=semver&style=flat-square&label=latest%20release)](https://github.com/nexa-suite/website/releases)

[Live site](https://nexa-suite.github.io/website/) · [Android apps](https://github.com/nexa-suite/mobile/releases/tag/v3.0.2) · [Project report](https://github.com/nexa-suite/mobile-report)

</div>

Nexa's public site introduces the product, the team, and the two mobile apps. The site is available in Spanish and English.

## Run locally

The site uses HTML, CSS, and JavaScript. From the repository root:

```sh
python3 -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). Try both languages, then follow the links from the home page to the product and team pages. GitHub Pages serves the site. The repository also includes a [Render configuration](render.yaml).

## Where to edit

| Path | What it contains |
| --- | --- |
| [index.html](index.html) | Home, product introduction, test-build links, and videos |
| [pages/](pages/) | Product, team, solutions, and legal pages |
| [assets/js/i18n.js](assets/js/i18n.js) | Spanish and English strings |
| [assets/](assets/) | Styles, scripts, fonts, and images |

The home page shows the AV2 product and team videos. Invited testers can open [Firebase App Distribution](https://appdistribution.firebase.google.com/) to install their builds. Testers sign in to the mobile apps themselves. [Nexa API](https://github.com/nexa-suite/api) handles accounts and business operations.

See [contribution guidelines](.github/CONTRIBUTING.md), [content sources](docs/content-provenance.md), [GitHub releases](https://github.com/nexa-suite/website/releases), and the [changelog](CHANGELOG.md). Follow the [security policy](.github/SECURITY.md) to report vulnerabilities.

Copyright © 2026 Nexa. All rights reserved.
