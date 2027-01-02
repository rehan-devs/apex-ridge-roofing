# Apex Ridge Roofing 🏠

A modern, fully responsive roofing company website built with React, TypeScript, and Tailwind CSS v4.

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?style=flat-square&logo=vite)

---

## Preview

> A professional roofing business website featuring smooth scroll animations,
> a before/after image slider, filterable project portfolio, contact form,
> and a fully responsive layout.

---

## Pages

| Page | Description |
|------|-------------|
| `/` | Hero, stats, services overview, why choose us, testimonials, CTA |
| `/about` | Mission, values, certifications, timeline, team |
| `/services` | Detailed service breakdowns, process steps, warranty info |
| `/projects` | Before/after slider, filterable project portfolio |
| `/contact` | Contact form, info sidebar, service area map, trust section |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| [React 18](https://react.dev) | UI framework |
| [TypeScript](https://typescriptlang.org) | Type safety |
| [Vite](https://vitejs.dev) | Build tool & dev server |
| [Tailwind CSS v4](https://tailwindcss.com) | Styling |
| [React Router v6](https://reactrouter.com) | Client-side routing |
| [Framer Motion](https://framer.com/motion) | Scroll animations |
| [Lucide React](https://lucide.dev) | Icons |

---

## Features

- ⚡ Lightning-fast Vite build
- 🎨 Custom design system with navy, orange, and charcoal palette
- 📱 Fully responsive — mobile, tablet, desktop
- 🎭 Smooth scroll-triggered animations via Framer Motion
- 🖼️ Interactive before/after image slider with touch support
- 🔍 Filterable project portfolio by category
- 📋 Contact form with validation and success state
- 🗺️ Service area section with region color coding
- 🌙 Custom scrollbar styling
- ♿ Accessible — semantic HTML, aria labels, keyboard nav
- 🚀 SEO-friendly structure

---

## Getting Started

### Prerequisites

- Node.js **18+**
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/apex-ridge-roofing.git

# 2. Navigate into the project
cd apex-ridge-roofing

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
The app will be running at http://localhost:5173

Project Structure
text

apex-ridge-roofing/
├── public/
│   ├── hero-roofing.jpg
│   ├── about-team.jpg
│   ├── residential-roof.jpg
│   ├── commercial-roofing.jpg
│   ├── before-roof.jpg
│   └── after-roof.jpg
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── ScrollReveal.tsx
│   │   └── BeforeAfterSlider.tsx
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── About.tsx
│   │   ├── Services.tsx
│   │   ├── Projects.tsx
│   │   └── Contact.tsx
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
└── package.json
Available Scripts
Bash

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Type check
npm run typecheck

# Lint
npm run lint
Images
Place the following images in the /public folder:

File	Used In
hero-roofing.jpg	Home hero background
about-team.jpg	About & Home sections
residential-roof.jpg	Services & Projects
commercial-roofing.jpg	Services & Projects
before-roof.jpg	Before/after slider
after-roof.jpg	Before/after slider
Tip: Use high-quality images from Unsplash or
Pexels while prototyping.

Customization
Colors
Edit the theme variables in src/index.css:

CSS

@theme {
  --color-navy-900: #0a192f;
  --color-orange-500: #e8751a;
  --color-orange-400: #f09030;
  /* ... */
}
Fonts
The project uses Outfit (headings) and Inter (body).
To change fonts, update the @theme block in index.css and
the <link> tags in index.html.

Content
All page content is defined as arrays at the top of each page file —
no CMS required. Just edit the data directly:

TypeScript

// src/pages/Home.tsx
const stats = [
  { value: '2,500+', label: 'Projects Completed' },
  { value: '18+',    label: 'Years Experience' },
  // ...
];
Deployment
Vercel (Recommended)
Bash

# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
Or connect your GitHub repo at vercel.com for automatic deployments
on every push.

Netlify
Bash

# Build the project
npm run build

# Drag and drop the /dist folder at netlify.com
<!-- gitpulse:contribution index="1" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="2" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="3" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="4" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="5" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="6" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="7" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="8" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="9" timestamp="2026-06-10" -->
<!-- gitpulse:contribution index="10" timestamp="2026-06-10" --><!-- gitpulse:contribution index="1788143299" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788191487" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788211108" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788226750" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788268001" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788289961" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788310145" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788352453" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788376405" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788397050" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788439027" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788462374" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788482818" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788525055" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788547782" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788568651" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788608345" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788630904" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788654888" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788695898" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788717684" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788741701" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788789528" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788809758" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788828866" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788871080" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788894929" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788915773" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788957879" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788980705" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1789001468" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789044208" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789066623" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789087789" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789130234" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789153133" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789174493" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789214299" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789236364" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789259851" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789304809" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789324370" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789346685" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789397057" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789416564" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789434624" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789477739" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789500707" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789520794" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789564169" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789586557" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789607122" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789650196" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789673615" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789693360" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789735415" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789757560" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789779524" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789820222" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789842317" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789864782" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789908715" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789928962" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789951837" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790002272" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790021761" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790040365" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790082415" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790105656" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790126130" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790169713" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790191592" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790211935" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790255626" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790279271" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790298520" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790342139" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790365815" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790385107" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790426432" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790449276" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790471116" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790515931" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790537560" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790558664" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790612882" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790648935" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790692656" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790713629" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790733021" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790779063" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790800384" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790819299" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790867180" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790887687" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790906449" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790951262" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790972510" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790991809" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791032549" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791054026" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791080688" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791121311" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791141106" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791164220" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791218911" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791254503" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791297903" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791319663" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791338764" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791385531" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791406811" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791426702" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791472415" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791493332" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791514050" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791557928" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791578001" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791597935" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791641646" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791661589" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791682415" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791729555" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791748498" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791770644" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791825810" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791861671" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791905732" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791925166" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791941755" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1791983933" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792007919" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792026766" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792069474" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792093317" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792112400" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792155669" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792178358" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792199031" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792238310" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792260590" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792283961" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792326415" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792348059" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792370953" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792423040" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792443168" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792460129" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792502457" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792525788" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792545470" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792589212" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792612520" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792631621" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792675684" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792698284" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792717978" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792760700" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792784820" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792804934" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792844840" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792866924" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792889420" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792933061" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792953828" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792976319" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793026302" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793048018" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793065750" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793109522" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793132792" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793152881" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793199106" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793220417" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793239581" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793285819" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793307155" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793327069" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793371815" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793391866" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793412091" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793456275" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793475840" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793497893" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793544308" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793563909" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793585218" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793641809" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793677803" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793720982" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793741389" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793760891" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793807847" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793828761" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793848227" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793894980" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793934666" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793979586" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793999794" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1794018735" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794062436" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794081183" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794103398" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794149168" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794168733" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794190960" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794248472" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794284953" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794326782" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794364321" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794412315" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794436130" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794454626" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794501310" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794539322" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794585318" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794606520" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794624870" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794667575" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794687950" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794709439" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794756125" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794775780" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794796460" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794851844" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794891433" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794936181" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794974490" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795021023" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795060699" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795107817" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795146705" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795192948" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795232691" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795276465" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795296421" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795315770" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795362945" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795383271" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795404632" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795463474" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795502767" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795548014" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795583607" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795631155" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795668124" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795716478" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795754838" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795801858" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795840297" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795883883" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795922923" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1795970617" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1796010992" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796071797" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796124595" timestamp="2026-12-01" -->
<!-- gitpulse:contribution index="1796218492" timestamp="2026-12-02" -->
<!-- gitpulse:contribution index="1796320274" timestamp="2026-12-03" -->
<!-- gitpulse:contribution index="1796383566" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796425149" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796443925" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796489369" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796528479" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796575744" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796615983" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796678743" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796716857" timestamp="2026-12-08" -->
<!-- gitpulse:contribution index="1796780372" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796857537" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796951243" timestamp="2026-12-11" -->
<!-- gitpulse:contribution index="1797037823" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797118938" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797204572" timestamp="2026-12-13" -->
<!-- gitpulse:contribution index="1797309050" timestamp="2026-12-15" -->
<!-- gitpulse:contribution index="1797391725" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797446361" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797476448" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797519133" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797538661" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797558998" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797604865" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797625128" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797645246" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797688310" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797708624" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797730826" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797775475" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797796036" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797817744" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797874523" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797910870" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797953645" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797974057" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797995089" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798039829" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798059855" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798081212" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798125967" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798146050" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798167232" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798212515" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798232816" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798253168" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798296046" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798314949" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798337747" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798383863" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798402918" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798425592" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798482839" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798518800" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798560821" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798600487" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798645938" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798667297" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798687513" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798732740" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798753675" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798774276" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798820560" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798859080" timestamp="2027-01-02" -->
<!-- gitpulse:contribution index="1798902332" timestamp="2027-01-02" -->
