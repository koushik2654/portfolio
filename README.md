# Portfolio

Personal portfolio website for **Venkata Koushik Ravuri** — Flutter Developer based in Hyderabad, India.

Currently a Software Developer at **MyClass Board** (Feb 2025–present), building Flutter apps used by 600K+ active users and helping maintain 550+ production apps. Also builds and publishes personal apps: AllEase (Play Store) and RiseUp (App Store). Previously a Software Developer Intern at Vrikoda Solutions. B.Tech in Computer Science & Engineering from Presidency University (2020–2024).

## Stack

Plain HTML, CSS, and JavaScript. No build step or dependencies (only Google Fonts for Geist and the Phosphor icon font).

## Design (approved, keep this)

This is the approved look and feel. Any future change, whether new content, a new section or a restyle, must keep this experience. Don't fall back to a generic template layout or a plain white background.

**Concept:** opening the portfolio should feel like opening one of my apps.

- **Colors:** dark first, with a warm near black background (`#131209`) and a school bus yellow accent (`#FFC31F`). The yellow ties to the live bus tracking work. The light theme is warm paper (`#F4F1EA`), never plain white. Only one accent color.
- **Intro splash:** a yellow "KR" mark with a loading bar plays once per browser session (about a second), then the hero content rises in.
- **Hero phone:** the centrepiece is a phone mockup cycling through live demos of my apps, with tabs underneath to switch between them:
  - Parent Portal: a bus moves along a map route while an "Attendance marked" notification slides in.
  - RiseUp: habits tick off and a streak ring fills.
  - AllEase: the Ease assistant answers a shopping question in a chat.
- **Skills ticker:** my core stack scrolls past under the hero.
- **Tagline:** a large statement ("From a school bus on the road to a parent's phone in real time, I build apps people rely on daily.") lights up word by word on scroll, with the key words in yellow.
- **Experience as a route:** each job is a "stop", and a yellow route line fills in as you scroll.
- **Projects as app listings:** cards with app icon tiles (yellow for live apps) and store badges. Projects from the resume come first, then older ones.
- **Contact:** a big "Let's talk." heading, a copy email button, and a form with inline validation.

**Visual rules:** these follow the `landing-page-design` skill.

- **Type:** Geist only, with Geist Mono for small labels and numbers. All text uses the named text style classes (`heading-*`, `title-*`, `body-*`, `caption-*`, `button-*`).
- **Spacing and corners:** spacing comes only from the `--s-*` tokens and corner radii only from the `--r-*` tokens.
- **Icons:** Phosphor icons, no emoji.
- **Backgrounds:** flat, with no gradients. The only gradient is on the hero heading text.
- **Motion:** every animation uses the `--ease` curve, and moves only transform and opacity. Each animation is replaced by a plain fade, or switched off, when the visitor's device has reduced motion turned on.
- **Copy:** no hyphens or em dashes in the text, and headings and buttons use sentence case.
- **Hero button:** only one main button in the hero, "View my apps".

See [CLAUDE.md](CLAUDE.md) for the class names and implementation details.

## Running locally

Open `index.html` directly in a browser, or serve it from this directory:

```
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Structure

- `index.html` — all markup, styles (inline `<style>` block), and scripts (intro splash, theme toggle, mobile menu, phone app previews, skills ticker, scroll reveals, tagline and route animations, contact form, project image carousel/lightbox)
- `404.html` — branded not found page (served by GitHub Pages)
- `assets/` — project screenshots (ResumePilot.ai carousel)
- `koushik.jpg` — hero photo
- `Rv_Koushik_software_Engineer.pdf` — downloadable resume

## Keeping content up to date

`Rv_Koushik_software_Engineer.pdf` is the source of truth for all career content on this site. Whenever the resume changes (new role, dates, bullet points, skills, education), update `index.html`'s About, Experience, Skills, and Projects sections to match. See [CLAUDE.md](CLAUDE.md) for the full content reference used to keep these in sync.
