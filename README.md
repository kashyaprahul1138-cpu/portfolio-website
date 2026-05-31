# Futuristic Personal Portfolio Website

> **GitHub Description**: A premium, production-ready Next.js 15 portfolio website. Crafted for electronics and embedded systems engineers, featuring glassmorphism design layouts, interactive CAN signal visualizers, and responsive project timelines.
> 
> **GitHub Tags**: `nextjs` `react` `tailwindcss` `framer-motion` `web-design` `portfolio` `frontend` `glassmorphism` `embedded-developer` `responsive`

---

## 🎨 Design Theme & Core Aesthetic

This website is styled using a modern **glassmorphic design system** with dark-mode parameters suited for a hardware/semiconductor focus:

* **Primary Dark Background**: `#030712` (Tailwind `slate-950`)
* **Neon Green Accents**: `#10B981` (Tailwind `emerald-500`) to evoke circuit boards and oscilloscope grids.
* **Component Styling**: semi-transparent cards with fine borders (`border-white/10`) and backdrop blurs (`backdrop-blur-md`).

---

## ⚡ Features

1. **Dynamic Project Showcases**: Filters projects dynamically by category (`VLSI`, `FPGA`, `Embedded`, `Edge AI`).
2. **Interactive Oscilloscope Simulator**: A canvas-based wave visualization that mimics frequency, phase, and amplitude adjustments in real-time.
3. **Hexadecimal CAN Data Decoder**: A mock tool where users input raw CAN frames (e.g., from the Blind Spot Project `0x2A0`) and parse the telemetry on the fly.
4. **Optimized SEO Layout**: Uses Next.js metadata API to configure rich OpenGraph properties and search index parameters.
5. **CI/CD Pipeline**: GitHub Actions file to run ESLint checks, build validation, and deployment triggers.

---

## 🛠️ Technology Stack

* **Core Framework**: [Next.js 15 (App Router)](https://nextjs.org/)
* **Runtime / Compiler**: React 19 & Turbopack
* **Styling**: Tailwind CSS 4
* **Animations**: Framer Motion 11
* **Icons**: Lucide React
* **Type Safety**: TypeScript 5

---

## 📂 Project Structure

```
portfolio-website/
├── .github/
│   └── workflows/
│       └── deploy.yml            # CI workflow for Vercel/Pages
├── public/
│   ├── assets/                   # Banners, project images, SVGs
│   └── structure.txt             # Visual map of file structure
├── src/
│   ├── app/
│   │   ├── layout.tsx            # Main HTML layout, fonts & metadata
│   │   ├── page.tsx              # Home landing page with main sections
│   │   └── globals.css           # Core styling tokens & animations
│   ├── components/
│   │   ├── navbar.tsx            # Navigation header
│   │   ├── project-card.tsx      # Reusable project wrapper
│   │   ├── wave-simulator.tsx    # Oscilloscope dashboard widget
│   │   └── can-decoder.tsx       # CAN telemetry widget
│   └── hooks/
│       └── use-media-query.ts    # Responsive layout helper
├── tailwind.config.ts            # Tailwind variables & themes
├── tsconfig.json                 # TypeScript compiler configurations
├── package.json                  # Dependencies & execution scripts
└── README.md                     # Project documentation
```

---

## 🚀 Installation & Setup

Ensure you have [Node.js (v18.0.0 or higher)](https://nodejs.org/) installed.

### 1. Clone the repository
```bash
git clone https://github.com/RahulKashyapSB/portfolio-website.git
cd portfolio-website
```

### 2. Install dependencies
```bash
npm install
```

### 3. Run the development server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### 4. Build for production
```bash
npm run build
```

---

## 🌐 Deployment Guide

### Vercel Deployment (Recommended)
This codebase is optimized to deploy out-of-the-box onto the [Vercel Platform](https://vercel.com/):

1. Go to your Vercel Dashboard and click **Add New > Project**.
2. Import this GitHub repository.
3. Vercel automatically detects Next.js configurations.
4. Click **Deploy**.

### Static Site Export (GitHub Pages)
If you wish to deploy to GitHub Pages, modify your `next.config.ts` to output a static export:

```typescript
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "export",
  images: {
    unoptimized: true, // Required for static exports
  },
};

export default nextConfig;
```
Then build the project to generate a static `/out` folder:
```bash
npm run build
```
You can then configure GitHub Pages to deploy from the `/out` directory.
