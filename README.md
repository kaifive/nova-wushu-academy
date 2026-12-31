# NOVA Wushu Academy

The public website for NOVA Wushu Academy, a wushu (Chinese martial arts)
school in Northern Virginia.

**Live:** [www.novawushuacademy.com](https://www.novawushuacademy.com)

## Pages

- **Home:** hero, academy overview, schedule preview, stats and FAQs
- **About:** the academy and its programs
- **Coaches:** coach profiles and credentials
- **Schedule:** weekly classes by level
- **Hall of Fame:** student competition results
- **Trial Class** and **Contact:** forms that send email through EmailJS

## Stack

Next.js 16 (App Router, static export) · React 19 · TypeScript · Tailwind CSS v4 ·
Framer Motion · Lucide icons · GitHub Pages with a custom domain · Google Analytics

The site is fully static, so hosting is free. A GitHub Actions workflow builds it
and deploys to GitHub Pages on every push to `main`.

## Editing content

Most content is data, not code:

- Coaches: [`src/data/coaches.json`](src/data/coaches.json)
- Class schedule: [`src/data/schedule.json`](src/data/schedule.json)
- Hall of Fame: [`src/data/hall-of-fame.json`](src/data/hall-of-fame.json)
- Stats and links: [`src/data/stats.ts`](src/data/stats.ts), [`src/data/links.ts`](src/data/links.ts)
- Images: `public/images/`

## Develop

Needs Node 22.

```bash
npm install
npm run dev     # http://localhost:3000
npm run lint
npm run build   # static site in out/
```
