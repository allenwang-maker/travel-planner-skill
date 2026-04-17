# Travel Planner — Claude Code Skill

A Claude Code skill that generates interactive, image-rich HTML travel itinerary pages.

## What it does

Given your travel dates, destinations, and hotel addresses, it produces a single self-contained HTML file with:

- **Day-by-day timeline** with verified walking/driving distances (via OpenRouteService)
- **Real landmark photos** sourced from Wikipedia
- **Countdown timer** to departure (auto-hides after the date passes)
- **Restaurant recommendations** matched to your daily route
- **Insider tips** — "you don't have to go inside, but definitely climb the steps for the view"
- **Travel phrases** with pronunciation guides
- **Mobile-first responsive design** — because you'll read this on your phone

## Installation

Copy the `travel-planner/` folder into your Claude Code skills directory:

```bash
cp -r travel-planner/ ~/.claude/skills/travel-planner/
```

Or clone and symlink:

```bash
git clone https://github.com/allenwang-maker/travel-planner-skill.git
ln -s $(pwd)/travel-planner-skill ~/.claude/skills/travel-planner
```

## Usage

In Claude Code, say:
- `/travel-planner`
- "帮我做一个旅行行程页面"
- "Plan a trip to Japan"

## Prerequisites

- **OpenRouteService API key** — Free at [openrouteservice.org](https://openrouteservice.org). Set up as MCP server or the skill will use `curl` directly.
- **GitHub CLI (`gh`)** — For deploying to GitHub Pages (optional).

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill instructions (7 phases from planning to deployment) |
| `design-system.md` | CSS variables, component patterns, animation reference |
| `pitfalls-and-fixes.md` | 12 real bugs encountered and their fixes |

## Example Output

See a live example: [europe-trip-2026](https://allenwang-maker.github.io/europe-trip-2026/)

## License

MIT
