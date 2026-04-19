<p align="center">
  <h1 align="center">Travel Planner</h1>
  <p align="center">
    A Claude Code skill that turns a simple prompt into a stunning, interactive travel itinerary — complete with verified routes, real landmark photos, and mobile-first design.
  </p>
  <p align="center">
    <a href="#-quick-start"><img src="https://img.shields.io/badge/Claude_Code-Skill-blueviolet?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMiAxNWwtNS01IDEuNDEtMS40MUwxMCAxNC4xN2w3LjU5LTcuNTlMMTkgOGwtOSA5eiIvPjwvc3ZnPg==" alt="Claude Code Skill"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License"></a>
    <a href="https://openrouteservice.org"><img src="https://img.shields.io/badge/Routes-OpenRouteService-orange?style=flat-square" alt="OpenRouteService"></a>
    <a href="https://en.wikipedia.org"><img src="https://img.shields.io/badge/Photos-Wikipedia_API-blue?style=flat-square" alt="Wikipedia API"></a>
  </p>
</p>

<br>

<p align="center">
  <img src="screenshots/hero.png" alt="Hero section with countdown timer and city overview" width="100%">
</p>

## What You Get

A **single self-contained HTML file** (zero dependencies, no build tools) with:

| Feature | Description |
|---------|-------------|
| **Route-Verified Timeline** | Every walking/driving segment validated via OpenRouteService API — no guesswork |
| **Real Landmark Photos** | Sourced from Wikipedia, not AI-generated placeholders |
| **Countdown Timer** | Live countdown to departure date, auto-hides after the trip starts |
| **Smart Daily Routes** | Optimized from your hotel address — no zigzagging across the city |
| **Booking Alerts** | Visual badges for reservations: must-book, recommended, walk-in OK, free |
| **Insider Tips** | "You don't have to go inside, but definitely climb the steps for the view" |
| **Travel Phrases** | Local language essentials with pronunciation guides |
| **Mobile-First** | Responsive grids, touch-optimized navigation, card layouts on small screens |

<br>

<p align="center">
  <img src="screenshots/timeline.png" alt="Day timeline with verified walking distances and landmark photos" width="100%">
</p>

<details>
<summary><strong>Mobile View</strong></summary>
<br>
<p align="center">
  <img src="screenshots/mobile.png" alt="Mobile responsive view" width="320">
</p>
</details>

## Quick Start

### Option A: Copy

```bash
cp -r travel-planner/ ~/.claude/skills/travel-planner/
```

### Option B: Clone & Symlink

```bash
git clone https://github.com/allenwang-maker/travel-planner-skill.git
ln -s "$(pwd)/travel-planner-skill" ~/.claude/skills/travel-planner
```

Then in Claude Code:

```
> Plan a trip to Barcelona and Sicily

> 帮我做一个东京5日行程页面

> /travel-planner
```

## How It Works

The skill follows a **7-phase workflow** — from collecting your preferences to deploying a live page:

```
Phase 1   Collect Info         Ask 4 questions: dates, hotel, fixed plans, style
  │
Phase 2   Route Planning       Design daily itineraries + verify ALL distances via API
  │
Phase 3   Image Retrieval      Fetch real landmark photos from Wikipedia (multi-language fallback)
  │
Phase 4   HTML Generation      Build the page in segments (1000+ lines, chunked to avoid timeout)
  │
Phase 5   Mobile Adaptation    Responsive breakpoints, table→card conversion, touch optimization
  │
Phase 6   Deployment           GitHub Pages with Actions workflow (optional)
  │
Phase 7   Handoff              File path, live link, booking checklist, update instructions
```

### Distance Verification (the secret sauce)

Every "10-minute walk" claim is **actually verified**:

```
Geocode:    https://api.openrouteservice.org/geocode/search?text={address}
Directions: https://api.openrouteservice.org/v2/directions/foot-walking?start={A}&end={B}
```

Segments over 2.5km are flagged with alternative transport suggestions (metro, bus, taxi).

## Project Structure

```
travel-planner/
├── SKILL.md                  # Core skill instructions (7 phases)
├── design-system.md          # CSS variables, 10 component patterns, animations
├── pitfalls-and-fixes.md     # 12 real bugs encountered + fixes
├── README.md                 # You are here
├── LICENSE                   # MIT
└── screenshots/              # README images
```

| File | What's Inside |
|------|---------------|
| [SKILL.md](SKILL.md) | Complete workflow: info collection → route planning → image retrieval → HTML generation → mobile adaptation → deployment → handoff |
| [design-system.md](design-system.md) | CSS custom properties, 10 reusable components (hero, sticky nav, timeline, cards, badges, collapsibles...), scroll animations, responsive patterns |
| [pitfalls-and-fixes.md](pitfalls-and-fixes.md) | 12 battle-tested fixes: scroll jank, mobile tap delay, Unsplash deprecation, ORS endpoint gotchas, CLS prevention, and more |

## Prerequisites

- **[OpenRouteService API Key](https://openrouteservice.org/dev/#/signup)** (free tier, 40 req/min) — for distance verification
- **Claude Code** — the AI coding assistant that runs this skill
- **GitHub CLI** (`gh`) — optional, for deploying to GitHub Pages

## Battle-Tested

This skill was built through real trip planning, not theoretical design. The [pitfalls-and-fixes.md](pitfalls-and-fixes.md) documents **12 real bugs** we hit and fixed:

| # | Bug | Root Cause |
|---|-----|------------|
| 1 | Scroll stickiness loop | `scroll-behavior: smooth` on `html` + JS scroll listeners = infinite loop |
| 2 | Tab click misalignment | Missing `scroll-margin-top` + image CLS |
| 3 | Mobile tap unresponsive | 300ms double-tap delay + small touch targets |
| 4 | Badge font inconsistency | Missing shared base styles on `.booking-ok` |
| 7 | Unsplash images 503 | `source.unsplash.com` deprecated; switched to Wikipedia API |
| 8 | ORS Geocode 404 | Geocode endpoint has no `/v2` prefix (but Directions does) |
| 12 | Confusing landmark names | Use local language first + Chinese translation: `La Pedrera (米拉之家)` |

Plus a **pre-flight checklist** to catch issues before shipping.

## Example Output

See a live page generated by this skill:

**[Europe Trip 2026 — Barcelona, Catania, Taormina](https://allenwang-maker.github.io/europe-trip-2026/)**

<p align="center">
  <img src="screenshots/details.png" alt="Practical travel information section" width="100%">
</p>

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/allenwang-maker/travel-planner-skill/issues) or submit a PR.

Ideas for contribution:
- New design themes (dark mode, minimalist, colorful)
- Additional API integrations (Google Places, weather history)
- Multi-language support for the generated page
- PDF export

## License

[MIT](LICENSE) — use it, modify it, share it.

---

<p align="center">
  <sub>Built with Claude Code. If this helped plan your trip, a star would make my day.</sub>
</p>
