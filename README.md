# Sohaib Ahmad — Portfolio Website (`SOHAIB.dev`)

Personal portfolio website for **Sohaib Ahmad** — AI Automation & Backend Developer, BSAI student at Abasyn University, Peshawar, Decode Labs Full Stack Development intern alum, and PIAIC Agentic AI learner.

- **Live Website:** [https://sohaibahmad.dev/](https://sohaibahmad.dev/)
- **GitHub Repository:** [https://github.com/sohaib25225-gif/portfolio](https://github.com/sohaib25225-gif/portfolio)

## Overview

A static, zero-build portfolio hosted on GitHub Pages with a custom domain (`sohaibahmad.dev`). The site uses a dark-noir and warm-gold theme (`#08080a`, `#131316`, `#e3b341`, `#f4efe3`) with Space Grotesk, Inter, and JetBrains Mono typography, responsive layouts, accessible landmarks, scroll-reveal animations, and reduced-motion support.

### Pages & Sections

- **Home (`index.html`):** Hero, About, Experience & Education timeline, Certifications (with Coursera verification links), Currently Learning, Services, Projects showcase, Skills, Free Resources (Codex CLI Setup Kit), Testimonial, Contact (WhatsApp, Email, LinkedIn, GitHub, Google Business Profile, CV PDF), and Footer social links.
- **YT AUTO (`yt-auto/index.html`):** Application homepage documenting the local multi-channel YouTube video automation pipeline and Google OAuth scope usage.
- **YT AUTO Privacy Policy (`yt-auto/privacy/index.html`):** Privacy policy detailing Google OAuth scopes, YouTube Data API v3 handling, local storage, and user revocation.

## Tech Stack

- **HTML5:** Semantic landmarks (`<nav>`, `<main>`, `<section>`, `<footer>`), Open Graph/Twitter metadata, and `Person` JSON-LD structured data
- **CSS3:** CSS custom properties, CSS Grid, Flexbox, responsive breakpoints, and `prefers-reduced-motion` support
- **Vanilla JavaScript:** Intersection Observer scroll reveals, accessible mobile navigation toggle, and clipboard copy helper
- **Hosting & SEO:** GitHub Pages with `CNAME`, `robots.txt`, `sitemap.xml`, and Google Search Console verification

## Repository Structure

```text
portfolio/
├── index.html                        # Main portfolio page
├── yt-auto/
│   ├── index.html                    # YT AUTO application homepage
│   └── privacy/
│       └── index.html                # YT AUTO privacy policy
├── assets/
│   ├── profile-hero.jpg              # Hero portrait photo
│   ├── og-image.png                  # Open Graph / social share image
│   ├── yt-auto-banner.png            # YT AUTO workflow banner
│   ├── Sohaib_Ahmad_CV.pdf           # Downloadable resume (PDF)
│   └── codex-setup-kit.zip           # Codex CLI Windows/Mac/Linux setup kit
├── CNAME                             # Custom domain (sohaibahmad.dev)
├── robots.txt                        # Search engine crawl directives
├── sitemap.xml                       # XML sitemap for sohaibahmad.dev
├── googlecad644650949327e.html       # Google Search Console verification file
└── README.md                         # Project documentation
```

## Local Preview

No build step or package installation is required.

```bash
git clone https://github.com/sohaib25225-gif/portfolio.git
cd portfolio
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Contact

- **Website:** [https://sohaibahmad.dev/](https://sohaibahmad.dev/)
- **GitHub:** [https://github.com/sohaib25225-gif](https://github.com/sohaib25225-gif)
- **LinkedIn:** [https://www.linkedin.com/in/sohaib-ahmad-181478367](https://www.linkedin.com/in/sohaib-ahmad-181478367)
- **Google Business Profile:** [Find me on Google](https://local.google.com/place?id=11314967718172447909)
- **Email:** sohaib25225@gmail.com
