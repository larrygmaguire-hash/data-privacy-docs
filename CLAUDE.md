# CLAUDE.md — data-privacy-docs

## What this is

A standalone, public Claude Code plugin that drafts GDPR / EU AI Act / ePrivacy / information-security documents for Irish, EU, and UK businesses. Derived from the Claude Desktop ("Cowork") `cowork-data-privacy` plugin and adapted for Claude Code distribution.

## Repository classification

- **Folder:** `Developer/published/` (public GitHub repo)
- **Distribution:** marketplace install via `/plugin` + manual drop-in fallback
- **Standalone:** must work with only its README. No hardcoded personal paths, no workspace assumptions, no credentials.

## Relationship to the Desktop version

The Desktop source lives at `~/Developer/local/data-privacy-plugin/` (packaged `.plugin`/`.zip`). This repo is the Claude Code fork. Changes that are platform-neutral (references, templates, voice rules, the interview flow) should be kept in sync between the two. Platform-specific differences:

| Aspect | Desktop (cowork-data-privacy) | Claude Code (data-privacy-docs) |
|---|---|---|
| Plugin name | `cowork-data-privacy` | `data-privacy-docs` |
| Branding | Cowork | GenAI Skills Academy / neutral |
| Output path | `Domains/17-Clients/...` (Cowork workspace layout) | Ask-the-user, default CWD / `deliverables/` |
| Distribution | `.plugin` archive | marketplace.json + GitHub repo |
| File links | `computer://` | plain saved-path report |

When updating jurisdiction references or templates, update both repos and note it.

## Structure

```
.claude-plugin/plugin.json        # manifest
.claude-plugin/marketplace.json   # single-plugin marketplace (source: "./")
commands/privacy.md               # /privacy slash command
skills/drafting-data-privacy-docs/
  SKILL.md                        # runtime flow, voice rules, pitfalls
  attribution.md                  # GenAI Skills Academy block
  references/                     # 5 jurisdiction/voice reference files (dated 2026-05-27)
  templates/                      # 10 pre-populated document templates
```

## Critical patterns

- **No workspace assumptions.** The skill must ask where to save. Never hardcode a directory layout — this plugin runs in strangers' environments.
- **Citations are load-bearing.** Every legal claim cites an Article/section. `[verify with lawyer]` flags carry forward into output by design — do not strip them.
- **Jurisdiction does not bleed.** UK provisions never appear in Irish output and vice versa.
- **Reference date matters.** Step 0 of the skill states the reference-material date (2026-05-27). Bump it whenever references are refreshed.

## Release checklist (per LMBIZOS release-checklist rule)

On any functional change: bump `version` in `plugin.json`, update the skill version line in SKILL.md, update README if behaviour changed, commit, push to origin (and `backup` remote if configured).
