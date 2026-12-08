# Portfolio – Mohamed Faiez ABID

> **En bref (FR)** : site portfolio statique en une seule page HTML (HTML/CSS/JS, sans dépendance), hébergé sur GitHub Pages. Il est responsive, propose un mode clair/sombre et une version française/anglaise. Il a été développé avec des outils d'IA générative (Claude, GitHub Copilot en mode Agent, Claude Code), puis relu et ajusté à la main. Le détail de chaque étape figure ci-dessous.

A static, single-page portfolio site (HTML/CSS/JS, no dependencies), hosted on GitHub Pages.

## Features

- **Responsive layout**: card grids adapt to the screen width, the main heading scales with the viewport, and the navigation links are hidden on screens narrower than 640px.
- **Light/dark mode**: follows the system preference by default. A toggle in the navigation bar overrides it, and the choice is saved in `localStorage`.
- **French/English**: a FR/EN switch in the navigation bar translates all visible text, the page title and the meta description, and updates the `<html lang>` attribute. The default is French, or English if the browser language is not French. The choice is saved in `localStorage`.
- **No dependencies**: one `index.html` file with inline CSS and JavaScript. It loads no frameworks, external fonts or CDN resources.

## Tech choices

The site is fully static because it only presents content and does not need a backend:

- **Nothing to run or maintain on a server**: no application server, database or build step. The file is served as is.
- **Free, simple hosting**: GitHub Pages serves static files straight from the repository, and pushing to `main` updates the site.
- **Fast and lightweight**: one HTML file with no external requests besides the page itself.
- **Small attack surface**: no server-side code, forms or user data.
- **Easy to read and change**: all content, styles and behaviour are in one file. Translations live in a single JavaScript object, keyed by `data-i18n` attributes.

## AI-assisted development

This site was built with generative AI tools. Each step is one commit:

| Commit | Tool | What was done | What I reviewed or fixed myself |
|---|---|---|---|
| `d4082c0` Initial version of the portfolio | Claude | First version of the page from my CV: structure, design and content (profile, skills, experience, projects, contact) | _To fill in_ |
| `5fd0e00` Add light/dark mode toggle | GitHub Copilot (Agent mode) | Light/dark mode toggle in the navigation bar, based on the system preference and saved in `localStorage` | _To fill in_ |
| `e714349` Add FR/EN language switch | Claude Code | FR/EN switch next to the theme toggle, English translation of all visible text, page title and meta description, browser-language detection, choice saved in `localStorage`, translated theme toggle label | Asked Claude Code to present its plan before changing anything |

### Examples of prompts used

- "Génère un site portfolio en une seule page HTML, sans dépendance, à partir de mon CV : profil, compétences, expérience, projets, contact."
- "In index.html, add a FR/EN language switch in the navigation bar, next to the theme toggle. […] Keep a single HTML file with no external dependency: store translations in a JS object and use data-i18n attributes. […] Show me the plan before editing."
- _To fill in_

## Deploying to GitHub Pages

1. Create a public repository named `Faiez92.github.io`.
2. Add `index.html` and this `README.md` to it.
3. In **Settings → Pages**, select the `main` branch and the `/ (root)` folder.
4. The site is available at `https://faiez92.github.io`.

## Next step

Add an AI assistant that answers questions about my career: RAG over my CV with LangChain, a FastAPI API, Docker and GitHub Actions CI/CD.
