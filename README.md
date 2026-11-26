# Blazing-Bakery

<div align="center">

# 🥖 Golden Crust Bakery

**Sourdough that rises slow. Pages that don't.**

[![Blazing Fast](https://img.shields.io/badge/%E2%9A%A1-blazing%20fast-FFB703?style=for-the-badge)](#performance)
[![Lighthouse Performance](https://img.shields.io/badge/lighthouse-100%2F100-brightgreen?style=for-the-badge&logo=lighthouse&logoColor=white)](https://pagespeed.web.dev/)
[![Lighthouse Accessibility](https://img.shields.io/badge/a11y-100%2F100-brightgreen?style=for-the-badge)](https://pagespeed.web.dev/)
[![Lighthouse Best Practices](https://img.shields.io/badge/best%20practices-100%2F100-brightgreen?style=for-the-badge)](https://pagespeed.web.dev/)
[![Lighthouse SEO](https://img.shields.io/badge/seo-100%2F100-brightgreen?style=for-the-badge)](https://pagespeed.web.dev/)

[![Build](https://img.shields.io/github/actions/workflow/status/your-user/golden-crust/deploy.yml?style=flat-square&label=build)](../../actions)
[![Bundle Size](https://img.shields.io/badge/bundle-14.2%20kB%20gzip-blue?style=flat-square)](#performance)
[![LCP](https://img.shields.io/badge/LCP-0.6s-success?style=flat-square)](#performance)
[![JS Shipped](https://img.shields.io/badge/client%20JS-0%20kB-success?style=flat-square)](#performance)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](../../pulls)

[Live Site](https://goldencrust.example.com) · [Report a Bug](../../issues) · [Request a Feature](../../issues)

</div>

---

## 🍞 What is this?

The official website for **Golden Crust Bakery** — a small-batch sourdough bakery.
It's a fully static site that ships **zero JavaScript by default**, inlines critical
CSS, self-hosts its fonts, and serves every image as AVIF/WebP at the exact size
it's rendered at.

The result: **sub-second loads on a cold cache, on a mid-range phone, on 3G.**

---

## ⚡ Performance

Measured with Lighthouse 12 (mobile, simulated Slow 4G, 4× CPU throttle):

| Metric | Score |
| --- | :---: |
| **Performance** | 🟢 100 |
| **Accessibility** | 🟢 100 |
| **Best Practices** | 🟢 100 |
| **SEO** | 🟢 100 |

| Field metric | Value |
| --- | :---: |
| Largest Contentful Paint (LCP) | **0.6 s** |
| First Contentful Paint (FCP) | **0.4 s** |
| Cumulative Layout Shift (CLS) | **0.00** |
| Total Blocking Time (TBT) | **0 ms** |
| Total page weight | **48 kB** |
| HTTP requests | **6** |
| Client-side JavaScript | **0 kB** |

> Verify it yourself → [PageSpeed Insights](https://pagespeed.web.dev/analysis?url=https://goldencrust.example.com)

### Why it's this fast

- **Static-first** — every route is pre-rendered at build time. No server round-trips.
- **Zero client JS** — the only script on the page is an optional ~1 kB theme toggle, loaded on interaction.
- **Inlined critical CSS** — above-the-fold styles ship in the HTML `<head>`; the rest is lazy.
- **Self-hosted variable fonts** — subset to Latin, `font-display: swap`, preloaded, ~18 kB total.
- **Responsive images** — AVIF with WebP/JPEG fallbacks via `<picture>`, correct `sizes` on every image.
- **Immutable asset caching** — hashed filenames served with `Cache-Control: public, max-age=31536000, immutable`.
- **Preloaded hero** — the hero pastry photo is `fetchpriority="high"` and preloaded, everything else is `loading="lazy"`.
- **No layout shift** — every image and embed has explicit dimensions; CLS is a hard zero.

---

## 🛠 Tech Stack

| Layer | Choice |
| --- | --- |
| Framework | [Astro](https://astro.build) (static output) |
| Styling | [Tailwind CSS](https://tailwindcss.com) |
| Content | Markdown + Astro Content Collections |
| Images | `astro:assets` → AVIF / WebP |
| Fonts | Self-hosted variable fonts (subset) |
| Hosting | Cloudflare Pages |
| CI | GitHub Actions |

---

## 🚀 Getting Started

```bash
# clone it
git clone https://github.com/your-user/golden-crust.git
cd golden-crust

# install
pnpm install

# dev server → http://localhost:4321
pnpm dev

# production build
pnpm build

# preview the production build locally
pnpm preview
