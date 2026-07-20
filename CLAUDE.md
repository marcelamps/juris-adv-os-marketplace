# CLAUDE.md

This file guides Claude Code (and other coding agents) working in this repository.

## What this repository is

`juris-adv-os-marketplace` is the **official Claude Code / Cowork plugin marketplace** for
**Juris-Adv-OS**, a single plugin that lets Brazilian lawyers ("advogados") search, validate,
and audit case law (*jurisprudência*) before citing it in a legal filing.

- Publisher: Sbroggio Advocacia & IA Combativa
- Audience: Brazilian lawyers — all content, prompts, and docs are in **Portuguese (pt-BR)**
- License: MIT, with an added commercial addendum (see `LICENSE`) disclaiming liability for
  AI-assisted validation and requiring the lawyer to do final human review before filing
- This repo is one of a family of similarly-structured "Adv-OS" marketplaces (linked in the
  README) — `ia-combativa-adv-os`, `marketing-adv-os`, `previdenciario-adv-os`,
  `trabalhista-adv-os`, `tributario-societario-adv-os`, `auditoria-contabil-os`,
  `licitacoes-adv-os`, `direito-medico-adv-os`. Each is a separate marketplace repo with its
  own plugin; this repo only concerns `juris-adv-os`.

This is **not** an application with a build/test/lint pipeline — there is no package.json,
no source code to compile, and no CI configured. The "product" is a set of Markdown-based
Claude Code plugin definitions (slash command, skills, hooks) plus JSON manifests.

## Repository structure

```
.claude-plugin/marketplace.json      # Marketplace manifest (lists available plugins)
LICENSE                              # MIT + commercial/liability addendum
README.md                            # Marketplace-facing docs (install instructions, etc.)
juris-adv-os/                        # The one plugin this marketplace distributes
  .claude-plugin/plugin.json         # Plugin manifest (name, version, description, author)
  CLAUDE.md                         # Internal-only notes for editing this plugin's source
                                      #   (explicitly NOT meant to be copied into the public
                                      #   marketplace-facing docs — see its own header)
  README.md                          # Plugin-facing docs (what it does, how to install/use)
  LICENSE                            # Same MIT + addendum as root
  commands/juris.md                  # `/juris` slash command definition (frontmatter + prompt)
  hooks/hooks.json                   # SessionStart hook (announces plugin availability only)
  skills/
    buscar-jurisprudencia/SKILL.md   # Search case law in official portals + aggregators
    validar-jurisprudencia/SKILL.md  # Validate each citation via a real WebFetch
    auditoria-pre-envio/SKILL.md     # Three-layer audit of nexus to the user's legal thesis
    formatar-citacao/SKILL.md        # Format approved citations (ABNT + ready-to-paste block)
```

There is no other code, no scripts, no tests, no config for linting/CI in this repo.

## Marketplace vs. plugin manifests

- **`.claude-plugin/marketplace.json`** (repo root): the marketplace manifest consumed by
  `claude plugin marketplace add`. It has an `owner`, and a `plugins` array; each entry has a
  `name`, a `source` (relative path to the plugin directory), a `description`, and an `author`.
  Currently it lists exactly one plugin: `juris-adv-os` at `./juris-adv-os`.
- **`juris-adv-os/.claude-plugin/plugin.json`**: the plugin's own manifest — `name`, `version`
  (semver, currently `0.1.0`), `description`, `author`. This is what gets installed via
  `claude plugin install juris-adv-os@juris-adv-os-marketplace`.

If a new plugin is ever added to this marketplace, it needs its own top-level directory (like
`juris-adv-os/`) containing its own `.claude-plugin/plugin.json`, plus a new entry in the root
`.claude-plugin/marketplace.json` `plugins` array pointing `source` at that directory.

## Plugin conventions (`juris-adv-os/`)

### Skills
Each skill lives in `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`)
followed by the skill's instructions in Markdown. Skill names are kebab-case Portuguese verb
phrases (`buscar-jurisprudencia`, `validar-jurisprudencia`, `auditoria-pre-envio`,
`formatar-citacao`). Each SKILL.md follows a consistent internal structure: a numbered rationale
section, a numbered workflow, an output template in a fenced Markdown block, and a "PROIBIÇÕES
ABSOLUTAS" (absolute prohibitions) section at the end.

### Commands
`commands/juris.md` defines the `/juris <tese>` slash command via frontmatter
(`description`, `allowed-tools`, `argument-hint`) and a numbered execution protocol that chains
the four skills together (search → validate → offer audit → offer citation formatting).

### Hooks
`hooks/hooks.json` defines a single `SessionStart` hook that only echoes an availability
message — it does not inject context or perform setup logic. This is intentional (see
Philosophy below).

### Core design philosophy — read before editing any skill
- **Anti-hallucination by design.** No citation may ever be marked ✅ VALIDADA unless an actual
  `WebFetch` on its declared URL succeeds AND the transcribed case-summary text (*ementa*) is
  actually found on the page. This is the plugin's entire value proposition — do not "simplify"
  this by having a skill assert validation without a real fetch.
- **Stock-first.** The plugin is built to work with only the native `WebSearch` and `WebFetch`
  tools. MCP servers like `firecrawl` or `perplexity` may be used as an *optional automatic
  fallback* (e.g. when native WebFetch hits anti-bot/JS-heavy pages), but must never become a
  hard dependency.
- **No orchestrator, no onboarding.** Each skill is self-contained; the only auto-chaining is
  `buscar-jurisprudencia` auto-invoking `validar-jurisprudencia` at the end of a search. Do not
  add a coordinator/orchestrator layer or setup wizard — "install it, run `/juris`, it works" is
  a deliberate constraint.
- **Legal disclaimer.** `auditoria-pre-envio` and `validar-jurisprudencia` must always end their
  output with the disclaimer that validation is AI-assisted and final human review before filing
  is the lawyer's exclusive responsibility. Don't drop this when editing those skills.
- Keep outputs structured (tables/Markdown blocks with explicit statuses like
  ✅/⚠️/🔴 or APROVADA/REVISAR/BLOQUEADA) rather than free-form prose judgments.

### Do not duplicate scope with the "mãe" (parent) plugin
Per `juris-adv-os/CLAUDE.md`, the `jurisprudencia-estrategica` skill in the sibling
`ia-combativa-adv-os` plugin handles strategic *integration* of case law into a legal filing
(hierarchy, argument-building). This plugin (`juris-adv-os`) is scoped strictly to *search and
validation* of case law. Keep that boundary when adding features.

## Language and content conventions

- All user-facing content (skill instructions, command prompts, README, manifest descriptions)
  is written in **Portuguese**, targeting Brazilian legal practice and citing Brazilian courts
  (STF, STJ, TST, TRFs, TRTs, TJs) and citation standards (ABNT NBR 6023/10520).
  Keep new content in Portuguese and consistent with the tone already used (direct, technical,
  written for lawyers — no need to explain basic legal terms).
- The word "jurisprudência" refers to case law/precedent, not "jurisprudence" as a discipline.
- Note: some root-level docs (like this file's English commentary) are meta/agent-facing rather
  than plugin-facing; don't confuse the two audiences when editing.

## Development workflow

There is no build step, package manager, test suite, or linter configured in this repo — changes
are made directly to the Markdown/JSON files described above. When making changes:

1. **Editing a skill**: modify the relevant `skills/<name>/SKILL.md`, keeping the frontmatter
   (`name`, `description`) accurate — the `description` is what triggers the skill, so keep it
   specific and keep trigger phrases current if behavior changes.
2. **Editing the command**: modify `commands/juris.md`; keep `allowed-tools` accurate to the
   tools the command's instructions actually rely on.
3. **Changing plugin metadata/version**: update `juris-adv-os/.claude-plugin/plugin.json`
   (and bump `version` per semver) — and update the corresponding `description` in the root
   `.claude-plugin/marketplace.json` if the plugin's capabilities changed.
4. **Adding a new skill**: create `skills/<new-skill-name>/SKILL.md` following the existing
   structure (rationale → workflow → output template → absolute prohibitions), update
   `juris-adv-os/README.md` and `juris-adv-os/CLAUDE.md`'s skill table, and wire it into
   `commands/juris.md` if it should be part of the `/juris` chain.
5. There is no automated validation to run — verify changes by reading the Markdown/JSON for
   correctness (valid YAML frontmatter, valid JSON in manifests/hooks) since there is no linter
   to catch mistakes.
6. Two READMEs exist and serve different audiences: the root `README.md` is the
   marketplace-facing doc; `juris-adv-os/README.md` is the plugin-facing doc show to users after
   install. Update both if a change affects what's advertised there. `juris-adv-os/CLAUDE.md` is
   explicitly internal-only per its own header and should not be mirrored into the public docs.

## Safety notes for agents

- Never weaken the anti-hallucination guarantees described above when touching
  `validar-jurisprudencia` or `auditoria-pre-envio` — those skills exist specifically so a
  ✅/APROVADA status can be trusted to mean a real fetch confirmed the citation.
- Don't add hard dependencies on non-stock MCP tools (e.g. `firecrawl`, `perplexity`) — they must
  remain optional fallbacks per the "stock-first" philosophy.
- The `.gitignore` excludes `.DS_Store`, Python artifacts (`__pycache__/`, `*.pyc`, `.venv/`),
  `node_modules/`, `dist/`, `*.log`, and `.claude/settings.local.json` — none of these are
  currently present in the repo; there's no Python or Node tooling actually in use here despite
  the ignore rules existing.
