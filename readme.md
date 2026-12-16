agents configs

## Setup

After cloning, link this config into `~/.claude` (or `$CLAUDE_CONFIG_DIR`):

```bash
./setup_claude.sh            # or -n / --dry-run to preview
```

Agents, skills, `CLAUDE.md` and `statusline-command.sh` are symlinked into the repo, so `git pull` updates them


`settings.json` is not linked; only its `statusLine` key is set to run the linked script (needs `jq`).
Existing files are moved to `~/.claude/setup_claude-backups/<timestamp>/`. Safe to re-run.

## Updating

After `git pull`:

```
Change                                 Run to update
-------------------------------------  ----------------------------------
skill content                          nothing - updated via link
agent content                          nothing - updated via link
user_CLAUDE.md                         nothing - updated via link
statusline-command.sh                  nothing - updated via link
new skill                              ./setup_claude.sh
new agent                              ./setup_claude.sh
renamed or deleted skill / agent       ./setup_claude.sh (removes old link)
setup_claude.sh                        ./setup_claude.sh
```

Restart Claude Code after running the script or changing `user_CLAUDE.md` or an agent.

## Agents.MD
Prefer AGENTS.MD - to keep your CLAUDE.local.md and still have Claude read AGENTS.md, set:
`/config -> Project instructions -> claude-md-and-agents-md`
