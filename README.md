# eroberer.github.io

Personal site: my projects, interests and profile links on a single minimal page.

🔗 **Live:** [eroberer.github.io](https://eroberer.github.io/)

## What's on the page

- **Projects:** each with its icon, a one-line summary, tech tags and site (or play) / source links
  - [tez](https://eroberer.github.io/tez-notes/): fast, native, offline notes and kanban app (Rust, GPUI)
  - [nazaar](https://github.com/eroberer/nazaar): AI code review for self-hosted Bitbucket pull requests (Java, Spring Boot)
  - [roketpin](https://eroberer.github.io/roketpin/): space-themed 3D pinball for mobile browsers (JavaScript, three.js)
  - [ball vs wall](https://eroberer.github.io/ball-vs-wall/): watch-and-root math race game (JavaScript, Canvas, PWA)
  - [nikah yolunda](https://eroberer.github.io/nikah-yolunda/): wedding prep helper for couples in Istanbul (React, TypeScript)
- **Interests**
- **Links:** [GitHub](https://github.com/eroberer) · [LinkedIn](https://www.linkedin.com/in/eroberer/) · [Medium](https://medium.com/@eroberer) · [HackerRank](https://www.hackerrank.com/eroberer)

## Design

- Single column, text first: system sans-serif for body text, monospace for labels and links
- Light and dark themes: follows the system setting by default; the button in the top-right corner switches between them and the choice is remembered in the browser
- No frameworks, no build step, no third-party requests (no web fonts, no analytics)

## Structure

```
index.html        the page
css/style.css     styles and light/dark color variables
img/              project icons (40×40, shown with rounded corners)
```

## Adding a project

Copy one `<article class="project">` block in `index.html`, change the name, tags, summary and links, and put its icon in `img/`. Push to `master` and GitHub Pages publishes it in a minute or two.
