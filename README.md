# tuantruong.fyi

Personal website of Minh Tuan Truong: finance, FP&A and the AI systems I build for finance teams.

Live at **[tuantruong.fyi](https://tuantruong.fyi)**

## What it is

A portfolio for finance and business leaders. The homepage covers who I am, the projects I'm building, business impact from my finance work, my path so far and how to get in touch. A second page, "How it is built", walks through how I use AI in finance, what I build and how I would roll it out in a company.

## How it's built

- **Plain HTML pages.** No framework, no build step, no dependencies. Markup, styles and scripts live in `index.html` and `agents.html`.
- **Two languages.** English and German, switched with a dropdown. The choice is remembered in the visitor's own browser.
- **Light and dark mode.** Follows the system setting by default, with a manual switch.
- **Generative graphics.** The hero and section visuals are drawn live on a canvas from simple glyphs (dots, crosses, squares). They react to the cursor and respect reduced-motion settings.
- **Privacy first.** No analytics, no cookies, no tracking, no contact forms. Fonts (Archivo, IBM Plex Mono) are embedded in the page, so no requests go to Google or other font providers. A privacy policy under the Swiss FADP is built in at `#privacy`.
- **Responsive.** Tested on desktop and mobile, with no horizontal scrolling.

## Files

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `agents.html` | "How it is built": How I use AI, What I build, Rolling it out |
| `n8n-workflow.jpg` | Screenshot of the CRM-to-forecast workflow, used on `agents.html` |
| `og-image-5.jpg` | Preview image for LinkedIn and other link previews |
| `apple-touch-icon.png` | Icon for phone home screens |

## Deployment

Hosted on [Netlify](https://www.netlify.com). Every push to `main` deploys automatically, usually within a minute.

To update the site:

1. Edit or replace `index.html` or `agents.html`.
2. Commit to `main`.
3. Netlify publishes the new version.

When the preview image changes, it gets a new file name (`og-image-6.jpg` and so on) so LinkedIn fetches the new one instead of a cached copy.

## Note on content

Demo content (names, policies, clients and numbers) is synthetic. Results describe my own work and contain no employer data.

Text, photos and design © Minh Tuan Truong. All rights reserved.
