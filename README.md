# TENPOSDA Alumni Website

A responsive, multi-page static website for the **TENPOSDA Alumni Association**, built with pure HTML5, CSS3, and Vanilla JavaScript.

## Overview

The site connects graduates, shares association news and events, and provides membership and chapter contact information using a unified emerald, gold, and cream visual theme.

## Pages & Features

- **Home (`index.html`)** — Landing page with hero crest, association overview, and an interactive alumni spotlight switcher.
- **About (`about.html`)** — Heritage, mission, and background of the TENPOSDA Alumni Association.
- **Events (`events.html`)** — Upcoming and past alumni gatherings with category filtering.
- **Directory (`directory.html`)** — Dynamic alumni directory with card rendering and search/filter functionality.
- **News & Stories (`news.html`)** — Community updates, spotlights, and alumni stories.
- **Membership (`membership.html`)** — Membership tier selection and an interactive FAQ accordion.
- **Contact (`contact.html`)** — Contact form, secretariat details, office hours, and global chapter listings.
- **Shared Styles (`base.css`)** — Central design tokens (emerald/gold palette), navigation bar, page heroes, footer, scroll-reveal transitions, and responsive breakpoints.

## Tech Stack

- **HTML5** — Semantic multi-page structure
- **CSS3** — Custom properties, Flexbox, CSS Grid, and scroll-reveal animations (`base.css` + page-specific styles)
- **JavaScript (ES6)** — Client-side DOM rendering, filtering, form feedback, and UI interactions
- **Typography** — Google Fonts (`Cinzel`, `Cormorant Garamond`, `Lato`)

## Getting Started

No build step or package installation is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/tenposda-alumni-website.git
   ```
2. Open `index.html` directly in any modern web browser, or serve the folder with a local static server (e.g., VS Code Live Server).

## Project Structure

```text
TENPOSDA ALUMNI/
├── index.html        # Main landing page
├── about.html        # Association heritage & about page
├── events.html       # Filterable events listing
├── directory.html    # Alumni directory with dynamic filtering
├── news.html         # News & alumni stories
├── membership.html   # Membership tiers & FAQ accordion
├── contact.html      # Contact form & global chapters
├── base.css          # Shared layout, typography, and theme variables
└── README.md         # Project documentation
```