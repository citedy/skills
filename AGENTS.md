# Agent Instructions — Citedy Skills

This file tells AI agents how to maintain and publish this package.

## Repository

- **GitHub**: https://github.com/Citedy/skills
- **npm**: https://www.npmjs.com/package/@citedy/skills
- **Local path**: `/Users/dmitrisergeev/Dev/citedy-skills`

## Directory Structure

```
citedy-skills/
├── package.json          # npm package config (bump version here)
├── bin/cli.js            # CLI installer (npx @citedy/skills install)
├── skills/               # All skills live here
│   ├── <skill-name>/
│   │   ├── SKILL.md      # Claude Code skill definition
│   │   ├── scripts/run.js # Executable extractor script
│   │   ├── references/    # Docs for the skill
│   │   └── agents/        # OpenAI/Codex agent configs
├── commands/              # Slash command templates
│   └── <command-name>.md
├── AGENTS.md              # This file
├── README.md              # Public documentation
├── LICENSE                # MIT
└── .env.example
```

## Adding a New Skill

### Skill Types

1. **Extraction skills** — have `scripts/run.js`, require API keys (e.g., AnyCrawl)
2. **Knowledge skills** — SKILL.md + references only, no scripts, no API keys (e.g., schema-markup, icon-design)
3. **Agent Team skills** — require Claude Code Agent Teams API (TeamCreate, TaskCreate, SendMessage)

### 1. Create skill directory

```
skills/<skill-name>/
├── SKILL.md              # Required — Claude Code reads this
├── scripts/run.js        # Optional — executable Node.js script (extraction skills)
├── references/           # Optional — docs, notes, checklists
└── agents/openai.yaml    # Optional — Codex/OpenAI config
```

### 2. Create slash command

Add `commands/<command-name>.md`:

```markdown
---
description: Short description of what the command does
---
Treat `$1` as a required URL/input.
If `$1` is missing, ask the user and stop.

Run:
\```bash
node .claude/skills/<skill-name>/scripts/run.js "$1"
\```

Then read the JSON summary and present key fields to the user.
```

### 3. Register in CLI catalog

Edit `bin/cli.js` — add entry to `CATALOG`:

```js
const CATALOG = {
  // ... existing entries
  newskill: {
    skill: "skill-directory-name",
    command: "command-name.md",
    description: "One-line description",
  },
};
```

### 4. Update README.md

Add the new skill to the table in README.md.

### 5. Bump version

In `package.json`, bump the version:
- New skill → minor bump (1.0.0 → 1.1.0)
- Fix/improvement → patch bump (1.0.0 → 1.0.1)

## Publishing Workflow

GitHub Actions are switched off in this repository (owner's decision, 2027-01-01). npm accepts this package only from the `publish-npm.yml` workflow (trusted publishing, no stored token), so a release switches Actions on for the time of the publish and off again. Release only when the owner asks for it.

```bash
# 1. Verify everything works
node bin/cli.js list

# 2. Commit the intended files by name on a branch, open a pull request, merge it into main
#    (package.json must carry the new version)

# 3. Switch Actions on, for actions made by GitHub only (needs repository admin)
gh api -X PUT repos/citedy/skills/actions/permissions -F enabled=true -f allowed_actions=selected
gh api -X PUT repos/citedy/skills/actions/permissions/selected-actions -F github_owned_allowed=true -F verified_allowed=false

# 4. Publish from main and wait for the result
gh workflow run publish-npm.yml -R citedy/skills --ref main
gh run list -R citedy/skills --workflow publish-npm.yml --limit 3 --json databaseId,headSha,status,createdAt
#    take the run that started just now and whose headSha is the current main
gh run watch -R citedy/skills <run-id> --exit-status

# 5. Switch Actions off as soon as the run ends, also when it failed or you were interrupted,
#    and never later than one hour. If a run is still going by then, stop it first: gh run cancel <run-id>
gh api -X PUT repos/citedy/skills/actions/permissions -F enabled=false
gh api repos/citedy/skills/actions/permissions -q .enabled   # must print false

# 6. Compare the published version with package.json: both lines must be the same
npm view @citedy/skills version
node -p "require('./package.json').version"
```

A push to `main` starts nothing while Actions are off, and switching them on later does not replay it: start the workflow by hand as in step 4. Do not run `npm publish` from a computer and do not create an npm token for it.

`citedy/dsh-telegram-bot` follows the same rule. Its `publish.yml` starts on a `v*` tag, so switch Actions on first, push the tag, wait for the run to end, then switch them off.

### Version bumping shortcut

```bash
npm version patch   # 1.0.0 → 1.0.1 (fixes)
npm version minor   # 1.0.0 → 1.1.0 (new skills)
npm version major   # 1.0.0 → 2.0.0 (breaking changes)
```

## Script Requirements

All `scripts/run.js` files MUST:

1. **Read API keys from environment or `.env.local`** — never hardcode
2. **Use relative paths** — `path.resolve(__dirname, ...)` for sibling references
3. **Write output to `/tmp/`** — JSON artifact with full extraction
4. **Print compact JSON summary to stdout** — for Claude to parse
5. **Print errors to stderr** — `console.error()`, then `process.exit(1)`
6. **Handle non-JSON API responses** — try/catch around `JSON.parse`
7. **Work with Node.js 18+** — no ESM-only dependencies

## Sync to saas-blog

After publishing, sync updated skills back to saas-blog:

```bash
# From saas-blog root
for skill in skills/*/; do
  name=$(basename "$skill")
  cp -R /Users/dmitrisergeev/Dev/citedy-skills/skills/$name .claude/skills/$name
  cp -R /Users/dmitrisergeev/Dev/citedy-skills/skills/$name .agents/skills/$name
done
```
