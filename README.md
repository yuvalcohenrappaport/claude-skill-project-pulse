# Project Pulse — Claude Code Skill

Multi-project health dashboard. Scans git activity, running services, and memory to flag stalling projects — so you know what needs attention, what to park, and what to kill.

## Installation

```bash
claude install-skill https://github.com/yuvalcohenrappaport/claude-skill-project-pulse
```

## Usage

```
/project-pulse
```

Builds a health table across all active projects with tiers: healthy, cooling, stalling, stale. Suggests actions for anything that's drifting.
