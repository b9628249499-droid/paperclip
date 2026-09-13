# Web Design Stack

Minimal, curated Claude Code stack for building premium, production-ready B2B / corporate / marketing websites and landing pages. Kept deliberately small — see "Do not combine" below before adding anything new.

## Installed

| Component | Type | Scope | Source |
|---|---|---|---|
| `frontend-design` | Skill (plugin `frontend-design@claude-code-plugins`) | project (`.claude/settings.json`) | github.com/anthropics/claude-code, official |
| `webapp-testing` | Skill (vendored, not a plugin) | project (`.claude/skills/webapp-testing/`) | github.com/anthropics/skills, official, Apache-2.0 |
| `design-guide` | Skill | project (`.claude/skills/design-guide/`) | Paperclip-internal |
| Figma MCP | MCP connector | session/org | claude.ai connector, official |
| Kernel MCP | MCP connector | session/org | claude.ai connector |

Config lives in `.claude/settings.json` (`enabledPlugins`, `extraKnownMarketplaces`) — committed to git, so any Claude Code session on this repo gets the same two plugins automatically.

## Purpose of each piece

- **`frontend-design`** — design principles skill. Forces a token system (color/type/spacing scale) to be decided *before* writing code, pushes for a distinctive hero/typography treatment, and explicitly names generic "AI-looking" patterns (purple gradients, uniform rounded corners, overused Inter, centered-everything layouts) to avoid. Use for any new page, landing section, or visual redesign.
- **`webapp-testing`** — Playwright-based visual QA. Takes the running dev server, screenshots it, inspects the rendered DOM, and can drive interactions (forms, clicks, viewport resizing for responsive checks). Use after `frontend-design` work to verify the result actually renders correctly — headless Chromium and Playwright are already preinstalled in this environment (`/opt/pw-browsers`).
- **`design-guide`** — Paperclip's own UI system reference (tokens, shadcn/ui conventions, component patterns specific to this repo). Use for anything touching `ui/`.
- **Figma MCP** — design-to-code and code-to-design bridge when a Figma file exists for the page being built.
- **Kernel MCP** — real browser control (`execute_playwright_code`, `manage_browsers`, screenshots) for tasks broader than local dev-server QA, e.g. checking a deployed URL or competitor sites.

## When Claude should use them

1. Starting a new landing page / marketing section → read `frontend-design` first, decide the token system, then build.
2. Touching Paperclip's own product UI (`ui/`) → `design-guide` + `frontend-design` together.
3. After any visual change → `webapp-testing` to screenshot and verify before calling the work done, across at least one desktop and one mobile viewport.
4. Design exists in Figma → Figma MCP for `get_design_context` / `get_screenshot` before implementing.
5. Need to inspect a live/deployed site rather than local dev server → Kernel MCP.

## Do not combine

- Do **not** install the `example-skills` bundle from `anthropics/skills` to get `webapp-testing` — it also ships `canvas-design`, `web-artifacts-builder`, and `theme-factory`, which are explicitly excluded here (see below). `webapp-testing` was vendored directly into `.claude/skills/webapp-testing/` for this reason.
- Do **not** install `web-artifacts-builder` — it targets single-file claude.ai chat artifacts (React+Tailwind+shadcn bundled into one HTML file), not a deployed production site. Wrong target for this repo.
- Do **not** install `canvas-design` — duplicates the `design` skill already available in this environment (Claude Design canvas for mockups).
- Do **not** install the community `design` plugin (marketplace `knowledge-work-plugins`) — it bundles accessibility-review/design-critique/design-handoff but drags in 6 unrelated MCP servers (Asana, Atlassian, Intercom, Linear, Notion, Slack) on top of the Figma MCP already connected. Overlap + bloat risk.
- Do **not** install `browser-use` — redundant with Kernel MCP + the preinstalled local Playwright/Chromium; two parallel browser-automation channels invite confusion about which one ran a given check.
- Do **not** install `theme-factory` — overlaps with the token-system methodology already inside `frontend-design`.
- Do **not** install any Apple HIG skill/plugin (community only, no official Anthropic one exists). All available options target native iOS/macOS/visionOS (SwiftUI/UIKit/AppKit), not web. Use Apple's design principles only as an unwritten reference — typographic restraint, spacing rhythm, motion discipline, accessibility — never as an installed dependency, and never as the site's visual identity.

## MCP connector status

- **Rams** (`installState: unknown`, no description, no resolvable tool list) — left untouched per instruction. Not enabled, not removed. Needs manual verification of its origin/purpose in claude.ai connector settings before any decision is made about it.

## `claude-code-setup` one-time audit (2026-09-13)

Ran the plugin's `claude-automation-recommender` skill logic against this repo, scoped to frontend/design relevance only. **Nothing below is installed** — recommendations only, for you to approve individually.

**Codebase profile:** pnpm monorepo, React 19 + TypeScript + Vite 6 + Tailwind v4 + shadcn/ui (`ui/`), Node/TS backend (`server/`), CLI (`cli/`). Playwright already used for `test:e2e` / `test:release-smoke`. No linter/formatter config found anywhere in the repo (no ESLint/Prettier/Biome).

- **MCP Servers:** `context7` — live, version-correct documentation lookup for React 19 / Tailwind v4 / Radix UI / shadcn while building, instead of relying on training-data knowledge of these fast-moving libraries.
- **Skills:** a custom `premium-b2b-web-design` project skill layering B2B-specific conventions (hero patterns, trust signals, pricing/feature sections, restrained motion) on top of `frontend-design` + `design-guide` — proposed as the next step below, not created yet.
- **Hooks:** none recommended — the repo has no linter/formatter to hook into, and inventing one is out of scope for a design-stack audit.
- **Subagents:** `ui-reviewer` — an accessibility-focused review subagent for the `ui/` package, given it's the only frontend-heavy part of this monorepo. Optional, not created.
- **Plugins:** none — `frontend-design` already covers this category; adding a second frontend plugin would violate the "compact stack" goal.

## Next step (proposed, not started)

Create a repo-level `premium-b2b-web-design` skill in `.claude/skills/` that encodes what "premium B2B/corporate" specifically means on top of the general `frontend-design` principles — reference sections for hero/trust-signal/pricing patterns, a short Apple-HIG-inspired restraint checklist (typography, spacing, motion — not visual identity), and pointers to run `webapp-testing` before calling any landing page done. Say the word and I'll draft it.
