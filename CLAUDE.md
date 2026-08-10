# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

This is a static site with no build step, package manager, or test suite.

- **Preview locally**: open `index.html` directly in a browser, or serve it: `python3 -m http.server` (visit `http://localhost:8000`)
- **No install, build, lint, or test commands exist** — there is nothing to run before editing HTML/CSS/JS directly

## Architecture

Everything lives in a single `index.html` file:

- **Design system**: corporate/professional — single accent color (`--accent`, blue) rather than the old multi-gradient theme, `Inter` for all type (no display font), no floating/animated background blobs. Theming uses CSS custom properties switched via `html[data-theme="dark"|"light"]`; one responsive breakpoint at `max-width:900px`. There is no external stylesheet — `style.css` was removed as dead code; do not reintroduce a `<link rel="stylesheet">` without moving all current styles into it.
- **Markup**: sections in page order — `nav` → `#home` (hero) → `#about` → `#skills` → `#experience` → `#projects` → `#contact` → `footer` → a global lightbox modal (shared by all project images, not just one project). Structural patterns to preserve when editing:
  - `#about` is a two-column `.about-grid`: prose on the left, a bordered `.about-facts` spec-sheet sidebar (`.fact-row` pairs) on the right — not the old 4-card grid below the text.
  - `#skills` is a stacked `.skills-list` of full-width `.skill-row`s (category label + tags), not a card grid.
  - `#experience` is a stacked `.exp-list` of `.exp-row`s, each a two-column grid: fixed-width `.exp-side` (company/period/location) + `.exp-main` (role + bullets).
  - `#projects` is a uniform `.projects-grid` (`auto-fit, minmax(330px,1fr)`) of equal-sized `.project-card`s — there is no more "featured" card spanning 2 columns; the ResumePilot carousel lives in a normal-sized card like every other project.
- **Scripts**: two inline `<script>` blocks near the end of the file, no external JS libraries or frameworks:
  1. Theme toggle — persists choice to `localStorage`.
  2. Contact form handler — `#contact-form` submit builds a `mailto:` link from the Name/Email/Message fields and navigates to it (no backend; there is no server-side form processing anywhere in this project).
  3. ResumePilot carousel (`#resumepilot-carousel`) — autoplay, dot navigation, prev/next — plus the shared lightbox with keyboard nav (Esc/arrows), used when any project image is clicked.
- **Assets**: `assets/` holds only the ResumePilot.ai carousel screenshots (`resumepilot-1.jpg` … `resumepilot-8.jpg`, JPEG, resized/compressed — keep new images similarly optimized rather than committing raw multi-MB screenshots). `koushik.jpg` is the hero photo. `Rv_Koushik_software_Engineer.pdf` is the downloadable resume linked from the nav.

When adding a new project card, follow the existing `.project-card` / `.project-tags` / `.project-links` markup pattern already used in `#projects` — all cards are uniform, so don't add a spanning/"featured" variant.

## Resume is the primary source of truth

`Rv_Koushik_software_Engineer.pdf` is the primary reference for all personal/career content on this site. Whenever the resume is updated (new role, new dates, new bullet points, new skills, education changes, etc.), the site content must be updated to match it — specifically `#about`, `#experience`, `#skills`, and `#projects` in `index.html`, plus the "Content reference" section below in this file.

When the user says the resume changed, or replaces `Rv_Koushik_software_Engineer.pdf`: read the new resume first, diff it mentally against the current site content and the reference below, and update both the HTML and this file's "Content reference" section so they stay in sync — don't treat the resume update as just a file swap.

## Content reference (site owner)

The page content is personal/biographical and lives directly in the HTML (no CMS or data file), so keep these facts consistent when editing `#about`, `#experience`, `#skills`, or `#projects`:

- **Venkata Koushik Ravuri** — Software Developer, based in Hyderabad, India. Open to new roles.
- **Current role**: Software Developer at **MyClass Board** (Feb 2025–present). Works on the Parent Portal platform (600K+ active users, 200+ production apps) — owns modules end-to-end (Attendance, School Store, Announcements, Class Diary), builds REST APIs in .NET Core MVC, Flutter mobile with Bloc/GetX/Streams, SQL Server schemas, Firebase push notifications. Notable impact: cut GraphQL API calls by 20%, reduced Android deploy time from days to under 1 hour via Gradle/CI optimization.
- **Prior**: Software Developer Intern at **Vrikoda Solutions** (Jul–Dec 2024) — ASP.NET e-commerce web apps, product catalog/order processing, API integration.
- **Education**: B.Tech in Computer Science & Engineering, **Presidency University**, Bangalore (2020–2024), CGPA 7.34/10. Focus on DSA, software development, system design; 300+ LeetCode problems solved.
- **Core stack**: C#/.NET Core/ASP.NET MVC, Flutter/Dart (Bloc, GetX, Streams), REST & GraphQL APIs, PostgreSQL/SQL Server/Redis/Firestore/MongoDB. Also explores Python data/ML tooling (NumPy, Pandas, Scikit-learn, TensorFlow) and is building AI-powered side projects (ResumePilot.ai, AllEase).
- **Featured projects** (see `#projects` for full descriptions): MyClass Board Parent Portal, Scalable URL Shortener, AllEase (AI marketplace), Edge Metrics Monitoring Agent, Doc Easy, ResumePilot.ai (multi-agent resume intelligence — the project with the image carousel).

When asked to update experience/projects/skills, prefer editing the existing section in place rather than restructuring, and keep new content in the same voice (first person, concise, metrics-driven bullet points).
