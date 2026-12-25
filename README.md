# Nkosinamandla Moyo Sangweni — Portfolio

Personal portfolio for **Nkosinamandla Moyo Sangweni**, a product designer based in
Zimbabwe. The site leads with problem-solving and is organised into two departments —
**Product Design** and **Graphic Design** — each linking to full case studies.

**Live site:** _add your GitHub Pages URL here once deployed_

## What's inside

| File | Description |
| --- | --- |
| `index.html` | Landing page — hero, Design Thinking approach, both departments, about, experience, credentials, contact |
| `smapay_case_study.html` | SmartPay — fintech payment gateway (product) |
| `SocialHub-UX-Case-Study.html` | SocialHub — AI social platform: 5 personas with 3D characters, user stories, Figma prototype evidence, live app (https://social-media-hub-app.vercel.app) |
| `train4work-case-study.html` | Train4Work Academy — brand identity system |
| `delight-cheese-case-study.html` | Delight Cheese — brand & packaging |
| `portfolio_1.html` | Graphic design portfolio — 7 print/brand projects |
| `ultrajoy-case-study.html` | Ultrajoy — full UX process for a live Victoria Falls booking marketplace (featured) |
| `cbz-case-study.html` | CBZ Holdings: UX case study for an unsolicited concept redesign of cbz.co.zw (live build: https://cbz-blush.vercel.app) |
| `posb-case-study.html` | POSB: UX case study for an unsolicited plain-language, accessibility-led concept redesign of posb.co.zw (live build: https://posb-redesign.vercel.app) |
| `ikanos-case-study.html` | Ikanós Pinnâh: product case study on redesigning my own AR prototype into a rental and property management product (live demo: https://ikainos-pinnar.vercel.app) |
| `assets/` | Screenshots used by the featured cards and the Ultrajoy, Ikanós Pinnâh, CBZ, POSB and SocialHub case studies |

Every project on the landing page links out to these files, so keep them together.

## Features

- **Two departments** — product work and a dark "gallery-wall" portal into the graphic portfolio, with each of the 7 graphic projects deep-linked.
- **Parallax mode** — a toggle in the top bar layers the page on scroll. Off by default on small/touch screens and for `prefers-reduced-motion`.
- **Mobile-first** — collapsible menu, 44px+ touch targets, safe-area insets, no horizontal scroll (verified at 320px and 375px).
- **Zero dependencies** — plain HTML, CSS and vanilla JavaScript. Fonts load from Google Fonts. No build step.

## Run locally

Just open `index.html` in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Push this folder to a GitHub repository (see below).
2. In the repo: **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose branch `main` and folder `/ (root)`, then **Save**.
5. Your site goes live at `https://<your-username>.github.io/<repo-name>/` in a minute or two.

## Credits

3D persona characters and props in `assets/socialhub/` (`char-*.png`, `prop-*.png`) are from [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji), MIT License, © Microsoft Corporation.

## Tech

Bricolage Grotesque · Inter · IBM Plex Mono · Oswald (graphic department). Warm-paper
palette with a cobalt "solution" accent and coral "problem" accent.

---

© 2026 Nkosinamandla Moyo Sangweni
