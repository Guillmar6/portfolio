# Guillmar Reyes - Portfolio

A responsive, single-page developer portfolio for Guillmar Reyes. The site presents selected GitHub projects, technical skills, social links, and a simple contact call-to-action in a warm editorial visual style.

## Live site

View the deployed portfolio on GitHub Pages:

**[guillmar6.github.io/portfolio](https://guillmar6.github.io/portfolio/)**

## Features

- Responsive layout for desktop, tablet, and mobile screens
- Hero section with personal introduction and GitHub profile link
- Selected project cards linked to GitHub repositories
- About section with technical skills and development interests
- Social links for GitHub, Facebook, and Instagram
- Scroll reveal animations powered by `IntersectionObserver`
- Accessible semantic HTML structure and descriptive metadata
- No framework, build step, or package installation required

## Project structure

```text
.
├── index.html
├── README.md
└── assets
    ├── css
    │   └── style.css
    └── js
        └── script.js
```

## Run locally

The portfolio is static and can be opened directly in a browser:

1. Open `index.html`.
2. Or serve the folder with any local web server, for example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deployment

This portfolio is hosted with **GitHub Pages** from the `portfolio` repository. Changes pushed to the published branch are served at:

`https://guillmar6.github.io/portfolio/`

Because the project is a static site, GitHub Pages serves `index.html` directly and does not require a build command or package installation.

## Customize the site

- Update the page copy, project descriptions, and repository URLs in `index.html`.
- Change colors, typography, spacing, and responsive rules in `assets/css/style.css`.
- Adjust scroll animation behavior in `assets/js/script.js`.
- Replace the contact email in the `mailto:` link with the preferred public email address.
- Update the social profile URLs when needed.

## Featured projects

The current portfolio links to these GitHub projects:

- [ODCI System](https://github.com/Guillmar6/ODCI-System)
- [Calculator Android Jetpack Compose](https://github.com/Guillmar6/Calculator_Android_Jetpack-Compose)
- [Website](https://github.com/Guillmar6/Website)
- [GoBuyExpress](https://github.com/Guillmar6/gobuyexpress)

## Technologies represented

The portfolio highlights experience with JavaScript/Node.js, C, C++, C#, Java, Kotlin, Dart, MySQL, PostgreSQL, Arduino, Git, and GitHub.
