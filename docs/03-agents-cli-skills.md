# Setting up `agents-cli` and its skills

`google-agents-cli` installs a set of "skills" (instruction files) that a coding agent such as the Antigravity CLI (`agy`) can use to plan, build, evaluate and deploy agents built with the Agent Development Kit (ADK).

## Install

```powershell
uvx google-agents-cli setup
```

This needs `uv` (installed with `irm https://astral.sh/uv/install.ps1 | iex`). It authenticates with your Application Default Credentials, installs the `agents-cli` tool and installs the skills globally.

## Skills installed

| Skill | Purpose |
|-------|---------|
| `google-agents-cli-workflow` | Plans and builds new agents end to end |
| `google-agents-cli-adk-code` | Writes and fixes ADK agent code |
| `google-agents-cli-scaffold` | Creates agent projects from templates |
| `google-agents-cli-eval` | Evaluates agents (eval cases, scoring) |
| `google-agents-cli-observability` | Tracing and monitoring |
| `google-agents-cli-deploy` | Deploys to Agent Runtime, Cloud Run or GKE |
| `google-agents-cli-publish` | Registers agents with Gemini Enterprise / Agent Registry |

## Warnings seen during setup

```
Warning: Could not check for legacy skills: 'npx' is not installed or not on PATH.
Warning: Could not install skills from https://github.com/google/agents-cli.
Falling back to the skills bundled with this CLI.
Warning: Installed 7 skills by copying them into ~/.agents\skills (npx skills was unavailable).
```

**Cause:** Node.js (which provides `npx`) was not installed. The tool fell back to copying the skills bundled with the CLI.

**Effect:** the same 7 skills are installed, but they are the bundled versions, and `agents-cli update` may not manage them later.

**Optional fix:**

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
# close PowerShell, open a new window, then:
uvx google-agents-cli setup
```

## Skills not visible in `agy`

`agy` loads skills when it starts. If you started it before running the setup, the new skills won't show. **Exit and restart `agy`**, then open the skills list. They appear under "Global skills" from `~/.gemini/antigravity-cli/skills`.

Check the folders if they still don't appear:

```powershell
Get-ChildItem "$env:USERPROFILE\.gemini\antigravity-cli\skills" | Select-Object Name, LinkType, Target
Get-ChildItem "$env:USERPROFILE\.agents\skills" | Select-Object Name
```

If the links are broken (symlinks can fail on Windows without Developer Mode), copy the folders instead:

```powershell
Copy-Item "$env:USERPROFILE\.agents\skills\google-agents-cli-*" "$env:USERPROFILE\.gemini\antigravity-cli\skills\" -Recurse -Force
```
