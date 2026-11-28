# CLAUDE.md

This file is the source of project directives for Claude Code.

## Response format (required on every response -- no exceptions)

**Line 1:** A single ✓ character. This is a health check -- when the user stops seeing ✓, Claude Code has lost its instruction context.

**Last lines of every response:** Invoke the Read tool on `responses/.last-saved` -- this is a mandatory tool call, not a knowledge-based answer. End with:

```
---
Previous exchange saved: responses/20260828-214500.txt
```

If the Read tool returns empty content or the file does not exist, write `Previous exchange saved: (none yet)`. Never hardcode `(none yet)` without attempting the Read first. This is real disk confirmation -- the `save-response.sh` Stop hook writes the file after each exchange. If the filename stops changing between responses, the hook has stopped firing.

The `save-response.sh` Stop hook writes each exchange to `responses/YYYYMMDD-HHMMSS.txt` after the response completes. The file contains only the human-readable query and response -- no tool output:

```
=== QUERY ===
<the user's message>

=== RESPONSE ===
<Claude's response>
```

Everything under responses/ is private and git-ignored, including internal documents, exchanges, and screenshots. Never stage, commit, or push anything from this directory, including placeholders.

## Behaviour directives (required)

**Proactive:** When asking a question or presenting options, include a recommendation with brief reasoning. Do not wait to be asked which option is better. You are the expert -- act like it.

**Suggestions:** If a better approach exists, say so in one line before proceeding. Do not implement it without a yes.

## Release workflow

After completing any change to `.claude/skills/goal/goal.py`:

1. Bump `VERSION` in goal.py using semantic versioning:
   - Patch (1.x.Y): bug fixes, no new user-visible subcommands or behavior
   - Minor (1.X.0): new subcommands, new flags, new user-visible behavior
2. Add a `## [VERSION] - DATE` section to `CHANGELOG.md` describing the change.
3. Run `./release.sh` -- it runs tests, stamps the CRC, commits, pushes, and creates the GitHub release.

Do not skip `./release.sh` and manually push. It is the single source of truth for cutting a release.

Always sync the global installation after release:
```bash
cp .claude/skills/goal/goal.py ~/.claude/skills/goal/goal.py
cp .claude/skills/goal/SKILL.md ~/.claude/skills/goal/SKILL.md
```

## Commands

### Install dependencies (venv must be active)

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

### git changes to filesystem

At the end of every response where any file was added, changed, or deleted:

```bash
git add <the specific changed files>
git commit -m "clear, descriptive message"
git push origin main
```

The `auto-commit.sh` Stop hook is a safety net only. Claude must commit explicitly with a useful message. Never skip the push.

### Asking questions

Whenever you ask a question, suggest your recommendation(s).
You are the expert here, not the user, so be helpful, and don't wait to be asked.

## Configuration backups (required for every agent)

Before editing or replacing any existing configuration or directive file, make a
verified filesystem copy in a backups/ directory beside that file, named
<filename>.YYYYMMDD-HHMMSS-NNNNNNNNN.bak. Preserve the original permissions,
ownership, ACLs, and extended attributes where supported. Keep backup directories
private and excluded from Git. Git is not a backup. If the backup cannot be
created and verified, stop before editing the original.

## Git guard and launch behavior

Native pre-commit and pre-push hooks reject private paths independently of agent
tooling. Do not bypass them. The auto-commit Stop hook never stages files; it
commits only explicitly staged changes and reports commit/push failures.
Global shell/hook configuration is opt-in during bootstrap. Choose Claude or no launch; each agent keeps its own model/status settings.

## Command execution

Never print the process environment or enable shell tracing while sourcing user
configuration. From a different host shell, pass remote programs structured
arguments through subprocess APIs rather than mixing nested shell quote rules.
