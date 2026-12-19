<h1 align="center">Rohit Ahi · Portfolio</h1>

<p align="center">
  <i>Software with purpose.</i><br>
  A fast, accessible, single-page portfolio built with plain HTML, CSS and JavaScript.
</p>

<p align="center">
  <a href="https://zestyrookie.github.io/SD-Assignment/"><b>Live site</b></a> ·
  <a href="https://www.linkedin.com/in/rohitahi">LinkedIn</a> ·
  <a href="https://github.com/Zestyrookie">GitHub</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen" alt="No dependencies">
  <img src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-181717?logo=github&logoColor=white" alt="GitHub Pages">
</p>

<p align="center">
  <img src="docs/home.png" alt="Portfolio home page" width="90%">
</p>

---

## Overview

This is my personal portfolio: a place to showcase the projects I've built, the cloud and AI programs I've completed, and how I like to work. The whole site is a single `index.html` file with no frameworks, no build step and no external requests, so it loads instantly and runs anywhere.

## Features

| | |
|---|---|
| **Light and dark themes** | Follows the system preference on first visit and remembers your choice afterwards. |
| **Single-page navigation** | Hash-based routing with animated transitions between Home, Projects, Work and Blog. |
| **Project detail pages** | Each project card opens its own page, generated from the card's content. |
| **Responsive layout** | Designed to work from small phones to large desktop screens. |
| **Accessibility** | Semantic markup, ARIA labels, and support for the `prefers-reduced-motion` setting. |
| **Copy email button** | One click copies my email address, with a fallback for browsers without clipboard support. |
| **Zero dependencies** | Plain HTML, CSS and vanilla JavaScript. Nothing to install. |

## Preview

| Home | Sections |
|:---:|:---:|
| <img src="docs/home.png" alt="Home" width="100%"> | <img src="docs/home-sections.png" alt="Home sections" width="100%"> |

| Projects | Project details |
|:---:|:---:|
| <img src="docs/projects.png" alt="Projects" width="100%"> | <img src="docs/project-details.png" alt="Project details" width="100%"> |

## Featured work

| Project | Description | Status |
|---|---|---|
| **Healthcare IoT Management System** | A hospital management system for monitoring and managing healthcare data. | Ongoing |
| **[PromptArmour](https://github.com/Zestyrookie/Prompt-Armour)** | An LLM privacy proxy that detects and masks sensitive data before it reaches a language model. | Completed |
| **Telegram Bot: University Event Booking** | A Telegram bot for browsing and booking university events. | Completed |

## Experience and learning

- **AICTE AWS AI-ML Virtual Internship**, May to Jul 2023
- **AICTE AWS Cloud Virtual Internship**, Sep to Nov 2023
- **AICTE Google Cloud GenAI and Google Android Development**, Aug 2024

**Core skills:** Python · SQL · Java

## Run locally

No installation is required. Clone the repository and open the file:

```bash
git clone https://github.com/Zestyrookie/SD-Assignment.git
cd SD-Assignment
open index.html
```

Or serve it with a local web server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project structure

```
SD-Assignment/
├── index.html      # The entire site: markup, styles and scripts
├── docs/           # Screenshots used in this README
└── README.md
```

## Customising

All content lives in `index.html`:

- **Content:** edit the HTML cards in each section.
- **Colours and themes:** change the CSS variables at the top of the `<style>` block.
- **Repository links:** update the `repositoryUrls` map in the `<script>` block.

## Contact

- LinkedIn: [linkedin.com/in/rohitahi](https://www.linkedin.com/in/rohitahi)
- GitHub: [@Zestyrookie](https://github.com/Zestyrookie)
- Email: use the **Copy email** button on the [live site](https://zestyrookie.github.io/SD-Assignment/)

---

<p align="center">
  <sub>BUILD · LEARN · IMPROVE</sub>
</p>