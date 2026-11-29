# AI Automation Portfolio (Next.js)

A single-page portfolio and sales site for a WhatsApp AI automation freelancer in Pakistan. It pairs a lazy-loaded 3D hero with a WhatsApp booking demo, case studies, pricing in PKR and an interactive ROI calculator.

> **Status: work in progress.** The layout and components are built, but `content/site.ts` still contains unfilled `{{PLACEHOLDER}}` values (client names, results, testimonials, site URL). Fill those in before deploying.
>
> My live portfolio is [muhammadfahad.vercel.app](https://muhammadfahad.vercel.app), built from the [Portfolio](https://github.com/MuhammadFahad-offcl/Portfolio) repository.

## What is in it

- **3D hero** built with React Three Fiber and loaded dynamically, with a static image fallback.
- **WhatsApp demo** that plays an animated sample booking conversation with a replay option, plus an embedded clinic-agent demo video with captions.
- **Selected work** case studies for the Clinic Receptionist AI and AI Contact Form Outreach, plus an "Also built" list that includes Campus2Career AI.
- **ROI calculator** that turns a business's manual hours into a yearly cost and potential saving in PKR, with a WhatsApp link that pre-fills the result.
- **Process, pricing and FAQ sections**, with a WhatsApp call to action on each.
- **Reduced-motion support** through Framer Motion's `useReducedMotion`.

All copy, prices, links and WhatsApp messages live in one file, `content/site.ts`, so the page can be re-skinned without touching components.

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| 3D | three.js, React Three Fiber, drei |
| Motion and icons | Framer Motion, lucide-react |
| Lint | ESLint with `eslint-config-next` |

## Getting started

You need Node.js 20 or newer.

```bash
git clone https://github.com/MuhammadFahad-offcl/ai-portfolio.git
cd ai-portfolio
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```text
app/                 layout, global styles and the single page
components/ui/       page sections (work, process, ROI calculator, WhatsApp demo, footer)
components/3d/       React Three Fiber hero objects and background nodes
content/site.ts      all copy, packages, links and WhatsApp messages
public/              images, demo video and captions, social preview image
```

## Before you deploy

1. Search `content/site.ts` for `{{` and `TODO` and replace every placeholder with real, approved content.
2. Set `metadata.siteUrl` to the deployed origin so social preview links resolve.
3. Remove any client or testimonial entry that is not a real, live client.
