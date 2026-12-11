# AI Company

A handbook and set of skills for running always-on AI agents (Claude Duet, Grok Bot, Meta Muse, and others) as if they were a company. The Decision-maker only makes the final call; the Chief of Staff takes each assignment, classifies it, assigns it to a department, tracks progress, and compresses whatever needs deciding into a one-page briefing.

The structure is platform-independent: the same roles and rules can run the whole company on a single platform, or move to another platform.

## Contents

| Location | What it is |
| --- | --- |
| `AI-Company-Operations-Manual.md` / `.docx` | The company manual: terms, decision rights, permissions lists, project process, communications protocol, duty cards, and all templates |
| `Code-of-Conduct.md` | The rules the Decision-maker has set: confirm before spending or going external, evaluate before implementing, break creative work down before making it, progress-report format, assignment sub-chat rules, Delegation Lock, and the three industry rules against runaway hierarchy — read before starting work |
| `Code-of-Conduct-Details.md` | The full version of the Code of Conduct: the articles, examples, tolerances, character-count rules, and execution checks — consult it when unsure |
| `styles/starship/duty-cards/` | The 9 public duty cards (Product Manager, R&D Department, Intelligence Department, Marketing Department, Sales Department, Operations Department, Red Team, Learning Coach, Domain Advisor), including Model Assignment |
| `skills/ai-company-operations/` | The Company Rules Skill, shared across the whole company — every agent must have it |
| `skills/aico-*/` | 10 Role Skills, one per role |
| `skills-duet/` | The merged version for platforms with only one agent: the five departments merged into `aico-departments`, and the Learning Coach and Domain Advisor merged into `aico-advisors` |

## Roles

| skill | Role |
| --- | --- |
| `aico-chief-of-staff` | Chief of Staff |
| `aico-product-manager` | Product Manager |
| `aico-red-team` | Red Team |
| `aico-learning-coach` | Learning Coach |
| `aico-domain-advisor` | Domain Advisor |
| `aico-rnd` | R&D Department |
| `aico-intel` | Intelligence Department |
| `aico-marketing` | Marketing Department |
| `aico-sales` | Sales Department |
| `aico-operations` | Operations Department |

## Styles (mods)

The org structure, rules, and roles have nothing to do with style — style is only names and role-play. `styles/standard/duty-cards/` is the default, style-free set of 9 duty cards; `styles/starship/duty-cards/` is the same set in Starship style. Anyone can define their own mod: copy a set and make it your own style, for example `styles/wuxia/duty-cards/` or `styles/taiwan-night-market/duty-cards/` — duties, processes, and rules stay the same, only the names change.

## How to install

- **Claude / Claude Duet:** Save them as skills on your Claude account; Duet shares the same account's skills. Install `ai-company-operations`, Chief of Staff, Product Manager, and Red Team, plus the two merged versions in `skills-duet/`, and you have the full set.
- **Grok Bot and other platforms that support SKILL.md and can run multiple agents:** Open one agent per role and give it the matching `skills/aico-*`; give `ai-company-operations` to all of them.
- **Platforms that cannot install skills (e.g. Muse):** Paste the SKILL.md contents into the instructions, or put them in a shared file space, and write in the instructions "read this before doing any work."

Every Role Skill looks for `ai-company-operations` when starting work; if it cannot find it, it reads the Company Brain's permissions lists and communications protocol instead. Every "capability to call on" is written as "use the platform's matching skill if it has one, otherwise follow these steps," so switching platforms does not break anything.

## Terms

- **Company Brain:** The file space shared by all agents, where progress and records live — not in any agent's own memory.
- **Company Mailbox:** The shared mailbox, used to assign work and deliver results to each other in a fixed subject-line format.
- **Making the final call:** The Decision-maker makes the final decision. Irreversible actions — spending money, sending or publishing anything externally, signing a contract, deleting data, changing account permissions — always require a final call.
- **Permissions List:** States for each matter whether it is "do it directly / do it then report / ask first / never do it"; anything not listed is always "ask first."
