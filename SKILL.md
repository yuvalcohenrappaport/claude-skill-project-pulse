---
name: project-pulse
description: Use when the user wants to check on all active projects, review what's stalling, or decide what to focus on next — manual invocation only via /project-pulse
---

# Project Pulse

Health dashboard for all active projects. Flags what's stalling so you can decide: continue, park, or kill.

## When to Use

**Manual only:** `/project-pulse`

Run periodically (weekly recommended) or when you feel scattered across too many things.

## Process

```dot
digraph pulse {
    "User runs /project-pulse" [shape=doublecircle];
    "Read project memories" [shape=box];
    "Check git activity per project" [shape=box];
    "Check running services on server" [shape=box];
    "Build dashboard" [shape=box];
    "Present table" [shape=box];
    "Ask: action needed?" [shape=diamond];
    "Update memory with decisions" [shape=box];
    "Done" [shape=doublecircle];

    "User runs /project-pulse" -> "Read project memories";
    "Read project memories" -> "Check git activity per project";
    "Check git activity per project" -> "Check running services on server";
    "Check running services on server" -> "Build dashboard";
    "Build dashboard" -> "Present table";
    "Present table" -> "Ask: action needed?";
    "Ask: action needed?" -> "Update memory with decisions" [label="yes"];
    "Ask: action needed?" -> "Done" [label="no"];
    "Update memory with decisions" -> "Done";
}
```

## Data Sources

1. **Memory files** — project entries in MEMORY.md (names, status, phase)
2. **Git logs** — last commit date, commit frequency (last 30 days)
3. **Server services** — pm2/systemd status via `ssh yuval@server`
4. **Cron jobs** — scheduled tasks still running

### How to Gather

**Git activity (run per project dir):**
```bash
git -C <project-dir> log -1 --format="%ar" 2>/dev/null  # last commit relative
git -C <project-dir> log --since="30 days ago" --oneline | wc -l  # activity count
```

**Server services:**
```bash
ssh yuval@server "pm2 list 2>/dev/null; systemctl list-units --type=service --state=running | grep -E 'job|telegram|substack|bodyguard' 2>/dev/null"
```

**Cron jobs:**
```bash
ssh yuval@server "crontab -l 2>/dev/null"
```

## Health Tiers

| Tier | Criteria | Color |
|------|----------|-------|
| **healthy** | Active in last 7 days OR running service with no issues | green |
| **cooling** | 7-14 days inactive, still relevant | yellow |
| **stalling** | 14-30 days inactive, needs a decision | orange |
| **stale** | 30+ days inactive | red |

For deployed services: also check if the service is actually responding, not just "running."

## Output — Dashboard Table

```
| Project | Last Activity | Phase/Status | Health | Service | Action? |
|---------|--------------|-------------|--------|---------|---------|
| job-auto | 2d ago | Running daily | healthy | ✅ cron | — |
| any-button | 18d ago | Phase 9 done | stalling | — | Next phase or park? |
| telegram-bot | 5d ago | Deployed | healthy | ✅ pm2 | — |
| substack | 25d ago | v1.1 complete | stalling | ✅ cron | Still relevant? |
| bodyguard | 1d ago | Running | healthy | ✅ agent | — |
```

## After the Dashboard

Ask one question: **"Any of these need attention, or should we park/archive something?"**

If the user decides to park a project:
- Update the project's memory file with status "parked" and reason
- Note the date

If the user decides to kill a project:
- Confirm first (irreversible-ish)
- Archive the memory entry
- Optionally stop services

If the user wants to resume a stalled project:
- Pull up the project memory for context
- Suggest next steps based on where they left off

## Tone

Dashboard first, opinions second. No judgment about having many projects — just visibility. If everything is healthy, say so and move on.

## Suggested Cadence

Mention once if the user hasn't run `/project-pulse` in 2+ weeks and starts a new project. Just a one-liner: "Haven't run /project-pulse in a while — want a quick check before starting something new?"
