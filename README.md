# Wayguard

**Predict road crashes before they happen.**

AI road safety software that detects hazards in dashcam and CCTV video and predicts crash hotspots, so road agencies and fleets can direct patrols, repairs and routing to the highest-risk road segments.

Marketing website and interactive product demonstration for Wayguard.

- Industry: AI, Public Safety & Security, Logistics & Transport
- Founder: Emeka Nwosu (Founder & CEO)
- Co-founder: Olawale Ogunbanjo (Co-founder & CTO)
- Co-founder: Temitope Adebayo (Co-founder, Transport Policy)
- Contact: emeka@wayguard.site
- Business model: Per-vehicle and corridor licences

## Stack

Vite · React 19 · TypeScript · Tailwind CSS v4 · React Router · Lucide React · Recharts.

No API keys or backend are needed. The workspace demo runs on seeded mock data kept in the browser (localStorage), and `npm test` runs the Vitest unit tests.

## Motion and interaction

- Custom cursor (`ring` style) that grows over links, shows labels on `data-cursor` elements and hides on touch devices
- First-visit preloader and a `shutter` route transition between pages
- Split-word headline reveals, scroll reveals, scroll parallax and pointer-following ambient light
- Magnetic buttons with a fill sweep, and 3D tilt cards with glare
- Everything falls back to static content for `prefers-reduced-motion`

## Getting started

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build into dist/
npm run preview    # serve the production build
npm test           # unit tests
```

Requires Node 20 or later.

## Routes

| Route | Page |
| --- | --- |
| `/` | Home — problem, solution, features, workflow, AWS, safeguards, customers, MVP, pricing, team, roadmap, FAQ |
| `/product` | Core features in detail |
| `/how-it-works` | Step-by-step workflow |
| `/use-cases` | Federal and state road safety agencies, Urban traffic management authorities, Logistics and haulage firms, Motor insurers |
| `/technology` | How Wayguard uses AWS (Kinesis Video Streams, Rekognition, SageMaker AI, Location Service, S3, DynamoDB, Bedrock) |
| `/security` | Safeguards and data handling |
| `/pricing` | Per-vehicle and corridor licences (illustrative) |
| `/about` | Story, principles and team |
| `/contact` | Contact and demo request (`?type=demo`) |
| `/privacy`, `/terms` | Legal drafts |
| `/workspace/*` | Interactive demo: Corridor risk workspace |

## Editing content

Everything — copy, founders, pricing, AWS services, theme colours and fonts, cursor and transition style, and the workspace data model — lives in `src/config/business.ts`. After changing the theme there, regenerate `src/theme.css` with the values shown in that file (or edit `src/theme.css` directly).

## Deploying

`npm run build` produces a static site in `dist/`. `vercel.json` (Vercel) and `public/_redirects` + `public/_headers` (Netlify / Cloudflare Pages) set the SPA fallback, security headers and caching.

The proposed AWS architecture is described in `docs/architecture.md`.

### Before launch

- Pricing, roadmap, FAQ, privacy notice and terms are drafts.
- The workspace uses fictional demo data; the organisation and people in it are not real.
