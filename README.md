# data-privacy-docs

![data-privacy-docs](assets/brand-card.png)

A Claude Code plugin for drafting data privacy, GDPR, EU AI Act, ePrivacy, and information security documents for Irish, EU, and UK businesses.

Built by Larry Maguire — [GenAI Skills Academy](https://genaiskills.io).

> **This is not legal advice.** The plugin produces starting drafts for review and adaptation by the client's Data Protection Officer and legal counsel. Every output carries a legal-review disclaimer, and several citations are deliberately flagged `[verify with lawyer]`.

## What this plugin produces

Ten document types, in either greenfield draft or suggested-edits mode:

| Document | Audience | Voice |
|---|---|---|
| Privacy Policy / Privacy Notice | Data subjects | Customer-facing definitive |
| Cookie Policy | Data subjects | Customer-facing definitive |
| Data Protection Complaints Procedure | Data subjects | Customer-facing definitive |
| Employee Privacy Notice | Workforce | Customer-facing definitive |
| Acceptable Use Policy (AUP) | Workforce | Internal directive |
| Data Subject Rights / DSAR Procedure | Internal | Internal directive |
| Data Breach Response Plan | Internal | Internal directive |
| Data Retention Schedule | Internal | Internal directive |
| Information Security Policy | Internal (apex) | Internal directive |
| DPA Article 28 template | Third parties | Contractual |

Suggested-edits mode uses an advisory hedged voice — the "Current state / Illustrative addition / Why this language / Open items for confirmation" structure for amending an existing client document.

## Installation

This is a standard Claude Code plugin. There are three ways to install it.

### Route A — Marketplace (recommended)

Add the marketplace and install the plugin from within Claude Code:

```
/plugin marketplace add larrygmaguire-hash/data-privacy-docs
/plugin install data-privacy-docs@genai-skills
```

Restart Claude Code (or reload) when prompted. The `/privacy` command and the `drafting-data-privacy-docs` skill become available.

### Route B — Local directory install

Clone the repo and add it as a local marketplace:

```
git clone https://github.com/larrygmaguire-hash/data-privacy-docs.git
```

Then in Claude Code:

```
/plugin marketplace add ./data-privacy-docs
/plugin install data-privacy-docs@genai-skills
```

(`/plugin marketplace add` accepts a local path as well as a GitHub `owner/repo` slug.)

### Route C — Manual drop-in (no plugin system)

If you only want the command and skill without the plugin wrapper, copy them into your user config:

```bash
# the slash command
cp commands/privacy.md ~/.claude/commands/

# the skill (folder and all)
cp -R skills/drafting-data-privacy-docs ~/.claude/skills/
```

Restart Claude Code. `/privacy` and the skill work as user-level extensions. You lose versioned-plugin updates this way, but it's the lowest-friction option.

## How to use

Run the slash command:

```
/privacy
```

The plugin walks through:

1. A mandatory user notice (verification responsibility, reference-material date) — confirm to continue
2. Delivery mode (greenfield or suggested-edits)
3. Document type(s) and jurisdiction
4. A shared organisation interview (once per session)
5. A document-specific interview
6. Attribution decision (GenAI Skills Academy block on/off)
7. Draft generation with the appropriate voice register
8. An eight-point self-check
9. Output to a save path you confirm (markdown master + optional `.docx`)

The skill also triggers without the command when the request clearly matches — "draft a privacy policy", "GDPR documents for [client]", "amend our AUP to cover AI use".

## Jurisdictions covered

- **Ireland / EU** — GDPR (Regulation (EU) 2016/679), Data Protection Act 2018, ePrivacy Regulations 2011 (SI 336/2011), EU AI Act (Regulation (EU) 2024/1689). Supervisory authority: Data Protection Commission.
- **United Kingdom** — UK GDPR (as amended by the Data (Use and Access) Act 2025), Data Protection Act 2018, PECR, Children's Code. Supervisory authority: Information Commissioner's Office.

UK divergences from EU GDPR are isolated to UK output and never bleed into Irish documents. Key UK-specific provisions handled: Article 6(1)(ea) Recognised Legitimate Interests (no balancing test), Articles 22A–22D replacing Article 22 for automated decisions, "reasonable and proportionate" DSAR search with stop-the-clock, new PECR cookie exemptions, IDTA + UK Addendum for international transfers.

## Plugin structure

```
data-privacy-docs/
├── .claude-plugin/
│   ├── plugin.json           # plugin manifest
│   └── marketplace.json      # single-plugin marketplace (Route A/B)
├── commands/
│   └── privacy.md            # /privacy slash command
├── skills/
│   └── drafting-data-privacy-docs/
│       ├── SKILL.md
│       ├── attribution.md
│       ├── references/        # 5 files: document-types, voice-and-structure, Ireland/EU, AI Act, UK
│       └── templates/         # 10 pre-populated markdown templates
├── LICENSE
└── README.md
```

## Keeping the references current

The reference files in `skills/drafting-data-privacy-docs/references/` are dated 2026-05-27. Refresh the research when:

- Material change to GDPR (post-2016 amendments)
- AI Act phase activation — key dates 02/08/2026 and 02/12/2027 — or AI Omnibus final text publication
- New EDPB / DPC / ICO guidance on AI or automated decision-making
- UK Data (Use and Access) Act 2025 implementing regulations or successor legislation

## Author

Larry Maguire — [larry@genaiskills.io](mailto:larry@genaiskills.io) · [https://genaiskills.io](https://genaiskills.io)

## Licence

MIT.
