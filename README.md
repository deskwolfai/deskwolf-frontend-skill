# DeskWolf Frontend Design Skill

The skill DeskWolf uses with Claude Code to build distinctive, production-grade web interfaces that don't look AI-generated.

It's a single `SKILL.md` — a system prompt Claude auto-invokes whenever you ask it to build a web component, page, or app. It pushes the model away from the generic Inter-font / purple-gradient / center-stacked-card look and toward intentional, cohesive, memorable design.

## What you get

- Optimizes every build for **desktop and mobile** with explicit viewport checks
- Commits to a **bold aesthetic direction** before coding (minimal, maximalist, editorial, brutalist, etc.)
- Picks **distinctive typography** — no Inter, no Arial, no system fonts
- Treats **motion, spatial composition, and background texture** as first-class concerns
- Blocks known AI clichés (purple gradients on white, predictable card grids, Space Grotesk convergence)
- Matches code complexity to the aesthetic — maximalist = elaborate, minimalist = precise
- Ships a **Local Service Business playbook** — page map, section order, and a local-SEO floor for client sites (accountants, plumbers, barbers, contractors)

## Install (per team member)

Skills live in your personal Claude home directory. Clone this repo into the skills folder and Claude picks it up automatically — no config, no restart.

### macOS / Linux

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/deskwolfai/deskwolf-frontend-skill.git ~/.claude/skills/frontend-design
```

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills" | Out-Null
git clone https://github.com/deskwolfai/deskwolf-frontend-skill.git "$env:USERPROFILE\.claude\skills\frontend-design"
```

The folder name **must** be `frontend-design` — that's how the skill registers its trigger.

## Verify it's loaded

Open Claude Code in any project and ask:

> Build me a landing page hero for a coffee roaster — surprise me with the aesthetic.

If the skill is loaded, Claude will commit to a specific design direction up-front (editorial? brutalist? art-deco?) instead of defaulting to a centered hero with Inter and a blue-purple gradient.

## Update

```bash
cd ~/.claude/skills/frontend-design
git pull
```

## How skills work (quick primer)

A Claude Code skill is a markdown file with YAML frontmatter:
- `name` — the identifier Claude uses internally
- `description` — what the harness reads to decide when to trigger the skill

Claude reads the full body as instructions whenever it detects a matching task. There's no code, no build step — it's pure prompt engineering distributed as a git repo.

## License

Based on the `frontend-design` skill pattern published by Anthropic. Redistributed with DeskWolf additions for internal team use.
