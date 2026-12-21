# occam

Minimalist reasoning skill for AI agents. Cuts speculative causes and premature layers while keeping facts and safety boundaries intact.

Pairs well with terse style skills: `occam` selects what stays; style rules shorten wording.

## Quick Setup

```bash
npx skills add fethan/occam -g
```

## Windows Junctions

```powershell
\$repoDir = "$env:USERPROFILE\.agents\occam-src"
git clone "https://github.com" \$repoDir
foreach (\$tool in ".claude", ".codex", ".cursor", ".gemini", ".copilot", ".opencode") {
  \$dest = "$env:USERPROFILE\$tool\skills\occam"
  New-Item -ItemType Directory -Force (Split-Path \$dest) | Out-Null
  New-Item -ItemType Junction -Path \$dest -Target "$repoDir\skills\occam" -Force | Out-Null
}
```

## License

MIT License
