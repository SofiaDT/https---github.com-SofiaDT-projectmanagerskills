# AGENTS.md

Guidelines for AI agents working in this repository.

## Repository Overview

This repository contains **Agent Skills** for AI agents following the [Agent Skills specification](https://agentskills.io/specification.md). Skills install to `.agents/skills/` (the cross-agent standard).

- **Name**: Project Manager Skills
- **GitHub**: [SofiaDT/projectmanagerskills](https://github.com/SofiaDT/projectmanagerskills)
- **Creator**: Sofia Torchia
- **License**: MIT

## Repository Structure

```
projectmanagerskills/
├── skills/                # Agent Skills
│   └── skill-name/
│       └── SKILL.md       # Required skill file
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Build / Lint / Test Commands

**Skills** are content-only (no build step). Verify manually:
- YAML frontmatter is valid
- `name` field matches directory name exactly
- `name` is 1-64 chars, lowercase alphanumeric and hyphens only
- `description` is 1-1024 characters

## Agent Skills Specification

Skills follow the [Agent Skills spec](https://agentskills.io/specification.md).

### Required Frontmatter

```yaml
---
name: skill-name
description: What this skill does and when to use it. Include trigger phrases.
---
```

### Frontmatter Field Constraints

| Field         | Required | Constraints                                                      |
|---------------|----------|------------------------------------------------------------------|
| `name`        | Yes      | 1-64 chars, lowercase `a-z`, numbers, hyphens. Must match dir.   |
| `description` | Yes      | 1-1024 chars. Describe what it does and when to use it.          |
| `license`     | No       | License name (default: MIT)                                      |
| `metadata`    | No       | Key-value pairs (author, version, etc.)                          |

### Name Field Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with hyphen
- No consecutive hyphens (`--`)
- Must match parent directory name exactly

**Valid**: `sprint-planning`, `risk-management`, `project-kickoff`
**Invalid**: `Sprint-Planning`, `-planning`, `project--kickoff`

## Writing Style Guidelines

- Keep `SKILL.md` under 500 lines
- Direct and instructional tone
- Second person ("You are an expert project manager")
- Bold key terms, use tables for structured data (RACI, risk registers, etc.)

## Git Workflow

- New skills: `feature/skill-name`
- Improvements: `fix/skill-name-description`
- Commit style: `feat: add sprint-planning skill`

## Checking for Updates

Once per session on first skill use, fetch `VERSIONS.md` from:
https://raw.githubusercontent.com/SofiaDT/projectmanagerskills/main/VERSIONS.md

Notify only if 2+ skills have updates or any has a major version bump.
