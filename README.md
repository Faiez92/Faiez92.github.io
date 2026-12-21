# Portfolio – Mohamed Faiez ABID

> **En bref (FR)** : site portfolio statique en une seule page HTML (HTML/CSS/JS, sans dépendance), hébergé sur GitHub Pages. Il est responsive, propose un mode clair/sombre, une version française/anglaise et un assistant IA qui répond aux questions sur mon parcours. Il a été développé avec des outils d'IA générative (Claude, GitHub Copilot en mode Agent, Claude Code), puis relu et ajusté à la main. Le détail de chaque étape figure ci-dessous.

A static, single-page portfolio site (HTML/CSS/JS, no dependencies), hosted on GitHub Pages.

## Features

- **Responsive layout**: card grids adapt to the screen width, the main heading scales with the viewport, and the navigation links are hidden on screens narrower than 640px.
- **Light/dark mode**: follows the system preference by default. A toggle in the navigation bar overrides it, and the choice is saved in `localStorage`.
- **French/English**: a FR/EN switch in the navigation bar translates all visible text, the page title and the meta description, and updates the `<html lang>` attribute. The default is French, or English if the browser language is not French. The choice is saved in `localStorage`.
- **AI assistant chat**: a floating button opens a chat panel where visitors can ask questions about my background. Questions are sent to the assistant's API (`POST /ask`) and answers are shown with their sources. It offers example questions, a 500-character limit, a message while the service wakes up, and clear error messages. It follows the FR/EN and light/dark settings and works with the keyboard (Escape closes it). API text is always rendered as plain text, never as HTML.
- **No dependencies**: one `index.html` file with inline CSS and JavaScript. It loads no frameworks, external fonts or CDN resources.

## Tech choices

The site is fully static because it only presents content and does not need a backend:

- **Nothing to run or maintain on a server**: no application server, database or build step. The file is served as is.
- **Free, simple hosting**: GitHub Pages serves static files straight from the repository, and pushing to `main` updates the site.
- **Fast and lightweight**: one HTML file that loads no external resources. The only other request is the call to the assistant's API, made when a visitor asks a question.
- **Small attack surface**: the site itself has no server-side code and keeps no visitor data, apart from the theme and language choices saved in the visitor's own browser. Visitors' questions are sent only to the assistant's API, which runs as a separate service.
- **Easy to read and change**: all content, styles and behaviour are in one file. Translations live in a single JavaScript object, keyed by `data-i18n` attributes.

## AI-assisted development

This site was built with generative AI tools. Each step is one commit:

| Commit | Tool | What was done | What I reviewed or fixed myself |
|---|---|---|---|
| `d4082c0` Initial version of the portfolio | Claude | First version of the page from my CV: structure, design and content (profile, skills, experience, projects, contact) | Chose the sections and what to publish (no phone number on a public site); checked every fact against my CV |
| `5fd0e00` Add light/dark mode toggle | GitHub Copilot (Agent mode) | Light/dark mode toggle in the navigation bar, based on the system preference and saved in `localStorage` | Reviewed Copilot's changes and tested the toggle in the browser (choice kept after a refresh, mobile width). A bug (both icons visible) slipped through and was fixed later in `acd1858` |
| `e714349` Add FR/EN language switch | Claude Code | FR/EN switch next to the theme toggle, English translation of all visible text, page title and meta description, browser-language detection, choice saved in `localStorage`, translated theme toggle label | Asked Claude Code to present its plan before changing anything |
| `5972c4b` Document AI-assisted development process in README | Claude Code | README rewritten in English with a French summary: features, tech choices, this table and the GitHub Pages deployment steps | Checked that the text matched what was actually done |
| `acd1858` Fix theme toggle showing both sun and moon icons | Claude Code | Fix for a bug from the light/dark mode commit, spotted on screenshots: both theme icons were always visible | Reviewed the cause (the `hidden` property has no effect on an `<svg>` element) and checked the fix in both themes |
| `2e301ab` Add AI assistant chat widget | Claude Code | Floating chat widget connected to the assistant API: answers with their sources, example questions, loading and cold-start messages, error handling, FR/EN and light/dark support, keyboard accessibility, API text rendered as plain text | Tested it on the live site, on desktop and on my phone over 4G; found that the API address was still a placeholder (fixed in `dc4697e`) |
| `dc4697e` Point chat widget to the production Cloud Run API | None (manual edit) | Chat widget connected to the production API on Google Cloud Run | Replaced the placeholder with the production Cloud Run URL myself, then checked the chat on the live site |
| `3204725` Update site content from new CV | Claude Code | Headline, profile, stats, skills, Société Générale and SAIPEM experience, assistant project card (now live, with a "Try the assistant" button) and training, in French and English | Asked Claude Code to present its plan before editing; chose to leave out internal team and module names and my employer's name, and decided which skills to mark as in training |

### Examples of prompts used

- "Génère un site portfolio en une seule page HTML, sans dépendance, à partir de mon CV : profil, compétences, expérience, projets, contact."
- "In index.html, add a FR/EN language switch in the navigation bar, next to the theme toggle. […] Keep a single HTML file with no external dependency: store translations in a JS object and use data-i18n attributes. […] Show me the plan before editing."
- "Add an AI assistant chat widget to index.html […] Render all API text with `textContent`, never `innerHTML` (XSS protection). […] No external dependency; keep a single HTML file. Don't change anything else."

## Deploying to GitHub Pages

1. Create a public repository named `Faiez92.github.io`.
2. Add `index.html` and this `README.md` to it.
3. In **Settings → Pages**, select the `main` branch and the `/ (root)` folder.
4. The site is available at `https://faiez92.github.io`.

## AI assistant

The chat widget is the front end of a separate project, [portfolio-assistant](https://github.com/Faiez92/portfolio-assistant): a RAG API over my profile, built with FastAPI, Mistral embeddings and ChromaDB, and deployed on Google Cloud Run (Paris). The API address is set in `API_URL` at the top of the script in `index.html`.
