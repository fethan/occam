# occam

An agent skill that applies Occam's razor to debugging, architecture, design, and decision-making.

Instead of trimming words, `occam` trims unverified assumptions, speculative root causes, and premature abstractions. It pairs cleanly with terse-output skills such as `caveman` (`occam` controls what to keep; `caveman` controls how short it is phrased).

## Install

### With `skills` CLI (global)

```bash
npx skills add fethan/occam -g
```

### Manual (Windows PowerShell, shared across local agents)

```powershell
git clone https://github.com "\$env:USERPROFILE\.agents\occam-repo"
root = "env:USERPROFILE\.agents\occam-repo\skills\occam"

\$targets = @(
  "\$env:USERPROFILE\.claude\skills\occam",
  "\$env:USERPROFILE\.codex\skills\occam",
  "\$env:USERPROFILE\.cursor\skills\occam",
  "\$env:USERPROFILE\.gemini\skills\occam",
  "\$env:USERPROFILE\.copilot\skills\occam",
  "\$env:USERPROFILE\.opencode\skills\occam"
)

foreach (target in targets) {
  New-Item -ItemType Directory -Force -Path (Split-Path \$target -Parent) | Out-Null
  if (-not (Test-Path \$target)) {
    New-Item -ItemType Junction -Path target -Target root | Out-Null
  }
}
```

## License

MIT
