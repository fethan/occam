# occam

Minimal reasoning skill for AI agents. Cuts unverified assumptions, speculative causes, and early abstractions.

## What it does

- Starts with the simplest cause that fits the evidence.
- Makes assumptions visible instead of hiding them.
- Rejects layers, flags, and abstractions that today's requirement does not need.
- Gives one cheap check before proposing a heavier fix.

## Install

CLI, global, all detected agents:

```powershell
npx skills add fethan/occam -g
```

CLI, one agent:

```powershell
npx skills add fethan/occam -g -a claude-code
```

List without installing:

```powershell
npx skills add fethan/occam -l
```

Remove:

```powershell
npx skills remove occam -g -y
```

Manual, Windows PowerShell:

```powershell
git clone https://github.com/fethan/occam.git "$env:USERPROFILE\occam"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\occam" -Target "$env:USERPROFILE\occam\skills\occam"
```

Manual, macOS/Linux:

```bash
git clone https://github.com/fethan/occam.git ~/occam
mkdir -p ~/.claude/skills
ln -s ~/occam/skills/occam ~/.claude/skills/occam
```

Adjust the skills directory for your agent. Claude Code uses `~/.claude/skills/`.

## Example

Input: "CI fails, local build passes. Should I rewrite the pipeline?"

Output: simplest cause first (environment drift), explicit assumptions, one version check, deferred rare causes.

## License

MIT
