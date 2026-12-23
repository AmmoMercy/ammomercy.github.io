# Chuanjian Li (李传健) — Academic Homepage

[![Website](https://img.shields.io/badge/Website-chuanjian.li-00369f?style=flat-square&logo=google-chrome&logoColor=white)](https://chuanjian.li)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Profile-4285F4?style=flat-square&logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=RjDNm88AAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--2250--1006-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0004-2250-1006)
[![ResearchGate](https://img.shields.io/badge/ResearchGate-Profile-00CCBB?style=flat-square&logo=researchgate&logoColor=white)](https://www.researchgate.net/profile/Chuanjian-Li-2)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-1e40af?style=flat-square)](./LICENSE)

Source repository for the personal academic website of **Chuanjian Li** ([chuanjian.li](https://chuanjian.li)) — Ph.D. Candidate in Electronic Information at the College of Computer and Data Science, **Fuzhou University**, and CSC-sponsored Joint Ph.D. Candidate & Research Intern at the **Centre for Frontier AI Research (CFAR), A\*STAR**, Singapore.

**Research Interests**: Tracking Differentiators (TD), Discrete-Time Optimal Control (DTOC), Active Disturbance Rejection Control (ADRC), Intelligent Optimization, and AI-Driven Control for Complex Engineering Systems.

---

## Site Highlights

- **Custom Domain & Global CDN**: Deployed automatically via GitHub Actions (`main` → `gh-pages`) and served through Cloudflare Pages at **[https://chuanjian.li](https://chuanjian.li)** with HTTPS.
- **Bilingual Support (EN / 中文)**: Automatic browser-language detection with persistent manual switching between English (`/`) and Chinese (`/zh/`).
- **Automated Publications & CV**: BibTeX-powered publications page (`_bibliography/papers.bib`), interactive CV (`_data/cv.yml`), and research news (`_news/`).
- **Custom Theme & Branding**: Aerospace/Academic Deep Blue light/dark palette (`_sass/_themes.scss`), LXGW WenKai Screen Chinese typography, and custom Liquid Glass `Li` favicon.

---

## Quick Maintenance Guide

| What to update | File |
| :--- | :--- |
| English homepage bio & education | [`_pages/about.md`](_pages/about.md) |
| Chinese homepage bio & education | [`_pages/zh.md`](_pages/zh.md) |
| Publications (BibTeX) | [`_bibliography/papers.bib`](_bibliography/papers.bib) |
| Curriculum Vitae (CV) | [`_data/cv.yml`](_data/cv.yml) & [`assets/json/resume.json`](assets/json/resume.json) |
| News & announcements | [`_news/`](_news/) |
| Social links & IDs | [`_data/socials.yml`](_data/socials.yml) |
| Site config & favicon | [`_config.yml`](_config.yml) |
| Theme colors & fonts | [`_sass/_themes.scss`](_sass/_themes.scss) |

Push any commit to `main` to trigger `.github/workflows/deploy.yml`, which builds the Jekyll site to `gh-pages` and updates [chuanjian.li](https://chuanjian.li) automatically.

---

## Credits & License

- Built with Jekyll and the [al-folio](https://github.com/alshedivat/al-folio) theme (MIT License).
- Personal content, configurations, and customizations in this repository are licensed under the **MIT + NO CLAUDE License (`MITNC-1.0`)**. See [`LICENSE`](./LICENSE) for full terms.
