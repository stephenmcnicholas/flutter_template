# CLAUDE.md: [App Name]

> Generated from flutter_template at project kickoff. This file says what this app is.
> How we work: `~/Developer/flutter_template/processes/CLAUDE.md`, the master copy for every app (this repo keeps no copy of `processes/`). Technical conventions: `~/Developer/flutter_template/CLAUDE.md`.

## Start of every session

1. Read `~/Developer/flutter_template/processes/CLAUDE.md`, the master copy of how we work. It may have changed since the last session.
2. Read `docs/STATUS.md`: the current state, blockers and next step.
3. Read `docs/decisions.md`, and the current round on the launch plan page.
4. Read `docs/glossary.md` and use its words.

## What this app is

[One paragraph: the problem it solves, who it's for, and why they'd pay. Taken from `docs/brief.md`.]

## Target market

[Country or region, who the users are, platform, price.]

## Milestones

| Milestone | Goal | Done when |
|---|---|---|
| [M1] | [what users can do at the end] | [one test anyone could check] |

Each milestone's scope, rounds and tickets are on the GitHub board and the launch plan page.

## Active modules

| Module | Included | Notes |
|---|---|---|
| auth | Yes / No | |
| database | Yes / No | |
| notifications | Yes / No | |
| ai | Yes / No | [vendor and model, if known] |
| payments | Yes / No | |
| onboarding | Yes / No | |
| sync | Yes / No | |

## Firebase and stores

- Firebase project ID: [project-id]
- iOS bundle ID: [com.stephenmcnicholas.appname]
- Android package: [com.stephenmcnicholas.appname]
- App Store Connect app record: [name, created yes or no]

## Key product decisions

The decisions themselves and their reasons are in `docs/decisions.md`. List here only the few that every session must know, each with its decisions entry title.

## Key files

| File | Purpose |
|---|---|
| `docs/brief.md` | The research brief the decision to build was based on |
| `docs/STATUS.md` | Where things stand right now. Overwrite it each session. |
| `docs/decisions.md` | Every decision and its reasons. Append only. |
| `docs/glossary.md` | One name for each thing |
| `docs/specs/` | One spec per feature, approved before any code. Start from `TEMPLATE.md`. |
| `.claude/launch-plan.json` | Launch plan settings (hidden from git) |

## GitHub

- Repo: stephenmcnicholas/[appname]
- Project board: [number]
- Launch plan page: [artifact URL]
