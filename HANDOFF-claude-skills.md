# Handoff: personal skills marketplace

Paste this whole file into a local Claude Code session on the computer that has your skills.

## Goal

One private GitHub repo, `wyatthamilton20-hash/claude-skills`, that is a Claude Code plugin marketplace named
`my-skills`. It holds all personal skills, grouped into one plugin per area (design, sales, ops...). Every
computer adds the marketplace once and then gets updates by auto-update.

## Already done (cloud session, 2026-12-01)

- `wyatthamilton20-hash/magic-ui` (public) is a working plugin and marketplace on `main`
  (PRs #1 and #2 merged). It has the hard rules, `references/screens.md`, `references/pages.md`, the campaigns
  showcase, `.claude-plugin/plugin.json` (`"skills": "./"`) and `.claude-plugin/marketplace.json`.
- Tested: `claude plugin validate .` passes; a clean install lists the `magic-ui` skill.
- The `claude-skills` repo was **not** created: the cloud session's GitHub access returned 403 on repo creation.

## Decisions made

- Private repo for personal skills. magic-ui stays public in its own repo and is listed by GitHub link, not copied.
- Group plugins by area, not one plugin per skill. A plugin is the on/off unit, and each enabled skill costs
  context (magic-ui is about 400 tokens always-on).
- `plugins/_template` is a copy-me folder, never listed in the marketplace.

## Steps for the local session

1. Create the repo: `gh repo create wyatthamilton20-hash/claude-skills --private --clone`, then `cd` into it.
   (Or create it at github.com/new, Private, no README, and clone it.)
2. Create the files in "Files" below exactly, then run `claude plugin validate .` (should pass with no warnings).
3. Find the existing personal skills: `ls ~/.claude/skills/` and any project `.claude/skills/` folders worth keeping.
   Skip `magic-ui` (it comes from its own repo).
4. Propose an area grouping (show me the list before moving anything). For each area:
   copy `plugins/_template` to `plugins/<area>`, set `name`, `version` and `description` in its `plugin.json`,
   move each skill folder into `plugins/<area>/skills/<skill-name>/`, and add the area to `marketplace.json`
   with `"source": "./plugins/<area>"`.
5. Check no skill folder holds secrets (API keys, tokens, client data) before committing. Flag any you find.
6. Validate again, commit, push to `main`.
7. On this computer: `/plugin marketplace add wyatthamilton20-hash/claude-skills`, install each area as
   `/plugin install <area>@my-skills` plus `/plugin install magic-ui@my-skills`, and turn on auto-update for
   `my-skills` in `/plugin` → Marketplaces.
8. Only after the plugins load: remove the old copies from `~/.claude/skills/` (including any `magic-ui` clone)
   so nothing loads twice. Uninstall any magic-ui plugin that was installed from the `magic-ui` marketplace.
9. Tell me the one-time setup lines for my other computers.

## Files

`.claude-plugin/marketplace.json`

```json
{
  "name": "my-skills",
  "owner": { "name": "wyatthamilton20-hash" },
  "metadata": { "description": "Personal Claude Code skills, grouped by area." },
  "plugins": [
    {
      "name": "magic-ui",
      "source": { "source": "github", "repo": "wyatthamilton20-hash/magic-ui" },
      "description": "First-pass design skill for any UI: hard rules, ship check, dashboards, app screens, pages and decks."
    }
  ]
}
```

`plugins/_template/.claude-plugin/plugin.json`

```json
{
  "name": "template",
  "version": "0.1.0",
  "description": "Copy this folder to start a new plugin. Rename it, then list it in .claude-plugin/marketplace.json."
}
```

`plugins/_template/skills/example-skill/SKILL.md`

```markdown
---
name: example-skill
description: One sentence on what this skill does and when Claude should use it. Claude reads only this line until the skill fires, so name the triggers.
---

# Example skill

Instructions Claude follows when this skill fires. Put long reference material in files next to this one and
say here when to read each.
```

`README.md`

````markdown
# claude-skills

Personal Claude Code skills, served as one plugin marketplace. Private.

## Set up a computer (once)

```
/plugin marketplace add wyatthamilton20-hash/claude-skills
/plugin install magic-ui@my-skills
```

Then open `/plugin`, go to Marketplaces, and turn on auto-update for `my-skills`. After that, a push to `main`
reaches every computer.

## Layout

```
.claude-plugin/marketplace.json   lists every plugin
plugins/<area>/                   one plugin per area (design, sales, ops ...)
  .claude-plugin/plugin.json
  skills/<skill-name>/SKILL.md    one folder per skill
plugins/_template/                copy this to start a new area (not listed, never installed)
```

Public skills that live in their own repo (magic-ui) are listed by GitHub link instead of copied here.

## Add a skill

1. Pick the area plugin (or copy `plugins/_template` to `plugins/<area>` and rename it in its `plugin.json`).
2. Add `skills/<skill-name>/SKILL.md` with a `name` and a `description` that says when to use it.
3. New area only: add it to `.claude-plugin/marketplace.json` with `"source": "./plugins/<area>"`.
4. Bump `version` in the area's `plugin.json`, then commit and push.
5. On a computer: `/plugin install <area>@my-skills` once. Later changes arrive by auto-update.

## Group by area, not by skill

A plugin is the unit you switch on and off. Each enabled skill costs a little context in every session, so keep
areas you don't use everywhere (sales on a design-only machine) as separate plugins.
````

## Notes

- If `/plugin install x --marketplace owner/repo` isn't recognized, the Claude Code version is older; use
  `/plugin marketplace add` then `/plugin install x@marketplace`.
- Other agents (Gemini CLI, Cursor, Codex) can't read this plugin format. Later, `npx skills add <repo>` can
  install individual skills into them.
