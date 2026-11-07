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

Project card order: projects listed on the resume come first (MyClass Board Parent Portal, AllEase, RiseUp, Doc Easy), followed by older projects that are not on the resume (ResumePilot.ai, Scalable URL Shortener, Edge Metrics Monitoring Agent). Keep the non-resume projects; just keep them below the resume ones.

When adding a new project card, follow the existing `.project-card` / `.project-tags` / `.project-links` markup pattern already used in `#projects` — all cards are uniform, so don't add a spanning/"featured" variant.

## Resume is the primary source of truth

`Rv_Koushik_software_Engineer.pdf` is the primary reference for all personal/career content on this site. Whenever the resume is updated (new role, new dates, new bullet points, new skills, education changes, etc.), the site content must be updated to match it — specifically `#about`, `#experience`, `#skills`, and `#projects` in `index.html`, plus the "Content reference" section below in this file.

When the user says the resume changed, or replaces `Rv_Koushik_software_Engineer.pdf`: read the new resume first, diff it mentally against the current site content and the reference below, and update both the HTML and this file's "Content reference" section so they stay in sync — don't treat the resume update as just a file swap.

## Content reference (site owner)

The page content is personal/biographical and lives directly in the HTML (no CMS or data file), so keep these facts consistent when editing `#about`, `#experience`, `#skills`, or `#projects`:

- **Venkata Koushik Ravuri** — **Flutter Developer**, based in Hyderabad, India, 2+ years of experience. Open to Flutter / mobile roles. Speaks English, Telugu, Hindi, Kannada.
- **Current role**: Software Developer at **MyClass Board** (Feb 2025–present), EdTech platform (parent, teacher and transport apps). Built school bus live tracking + student boarding (background GPS); part of the native Java/Kotlin → Flutter migration; maintains 550+ production apps. Parent Portal app (600K+ active users) modules: Attendance (GraphQL real-time sync), Announcements (FCM + Firestore listeners), School Store (from scratch), Class Diary (GetX). Uses GetX/Bloc/Streams. Impact: cut GraphQL API calls by 20%, Android release time from several days to under an hour (Gradle fixes, modularisation, CI/CD). Also builds .NET Core Web APIs + stored procedures and handles store releases.
- **Prior**: Software Developer Intern at **Vrikoda Solutions** (Jul–Dec 2024) — ASP.NET e-commerce web apps (product catalogues, customer data, order processing), API integration, bug fixes, testing.
- **Education**: B.Tech in Computer Science & Engineering, **Presidency University**, Bengaluru (2020–2024), CGPA 7.34/10. 300+ LeetCode problems solved.
- **Skills** (resume categories, mirrored in `#skills`): Mobile; State & Architecture (GetX, Bloc/Cubit, Provider, get_it, go_router, freezed, Clean Architecture, MVC); Data & Storage (Drift, offline-first sync, Firestore, PostgreSQL, MongoDB, Redis); APIs & Backend (REST, GraphQL, .NET Core/C# Web API, stored procedures, AWS Lambda, Supabase, Spring Boot); Integrations (FCM, local notifications, background GPS, Razorpay, Google & Apple Sign-In, Apple Health/Health Connect); Testing & Release; Tools & Other (incl. Python, C++, SQL, Gemini, RAG, vector search).
- **Featured projects** (see `#projects` for full descriptions): MyClass Board Parent Portal, Scalable URL Shortener, AllEase (hyperlocal marketplace, live on Play Store, co-built, allease.in), RiseUp (offline-first productivity & fitness app, live on App Store, built solo), Edge Metrics Monitoring Agent, Doc Easy (solo), ResumePilot.ai (multi-agent resume intelligence — the project with the image carousel).

When asked to update experience/projects/skills, prefer editing the existing section in place rather than restructuring, and keep new content in the same voice (first person, concise, metrics-driven bullet points).
