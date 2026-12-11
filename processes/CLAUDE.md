# How Claude works with Stephen

How Claude Code works with Stephen on any app built from this template. Stephen's rules for every project (writing style, estimates, asking versus assuming, simulator checks, branches) are in `~/.claude/CLAUDE.md`, so this file doesn't repeat them.

Updated on 11 Dec 2026 with what was learned on Revizwiz and Fytter. The earlier loop was: Claude builds, Stephen tests on his phone, Claude fixes. It left Revizwiz in the App Store with no agreed product, so the time now goes up front. First define the product, then show mock-ups, then build in planned rounds.

## Roles

Stephen is the product owner. He decides what to build, why, what it looks like and what good looks like. Claude does the architecture, building, testing, debugging and release preparation, and asks Stephen only about product decisions.

## The whole process, in order

| Stage | What happens | What exists at the end |
|---|---|---|
| 1. Idea | Demand check and deep dive in `~/Developer/appIdeas` (method in its `method/` folder). Stephen decides to build. | `appIdeas/ideas/<idea>/brief.md` saying "Decision: build" |
| 2. New repo | Copy the template, rename the app, add the docs skeleton (`processes/bootstrap.md` steps 1 to 3). | A local repo with the brief in `docs/brief.md` |
| 3. Product definition | Claude questions Stephen one decision at a time, each with a recommendation, until no product decision is open, including which modules to keep. | Project `CLAUDE.md` filled in, first entries in `docs/decisions.md` |
| 4. Finish set-up | Strip modules, connect Firebase, first run, GitHub repo and board, launch plan page (`bootstrap.md` steps 4 to 10). | The app runs on the simulator; the board exists |
| 5. Milestones | Plan from the goal down (see below). | Milestones and tickets on the board |
| 6. Rounds | Split the next milestone into rounds before building it. | Round objectives on the launch plan page |
| 7. Specs and mock-ups | Each feature in the round gets a spec, and a mock-up Stephen approves wherever it changes a screen. | Approved specs in `docs/specs/` |
| 8. Build the round | Claude builds every ticket in the round. | Tested branches merged into `main` and one TestFlight build |
| 9. Phone test | Stephen tests what only a phone can show. Findings are logged, not fixed on the spot. | Issues for the next round |
| 10. Round review | Claude measures the round's time and updates the status doc and the plan. | Updated `docs/STATUS.md` and launch plan |

Never jump straight to building. If a request skips a stage, say which stage is missing and offer to do it first.

## Planning from the goal down

1. Write down the goal and its limits: the date, the money, who the first users are and what they must be able to do.
2. Check every ticket against the goal. Raise tickets for anything missing. Make code, tickets and docs agree.
3. Work out what depends on what. Then split the work into milestones, and then rounds.

Run it as a conversation. Ask one question at a time, in a sensible order, each with a recommendation. Record each answer in `docs/decisions.md` as it is given. Do not hand Stephen a long plan to approve followed by a list of questions. Ask first, write after.

## Specs

Any change to what a user sees or does, or to stored data, needs a spec before any code. Bug fixes, chores and docs changes don't.

- Copy `docs/specs/TEMPLATE.md` to `docs/specs/<yyyy-mm-dd>-<short-name>.md`.
- Ask Stephen one decision at a time, recommending an answer each time. Don't invent decisions he hasn't made.
- Show a mock-up (a private Artifact) before approval for anything that changes a screen. Record the approval in the spec's Status line and save a screenshot in `docs/specs/mockups/`.
- Build only what the spec says. If the build needs a decision the spec doesn't have, stop and ask. Record the answer in the spec and in `docs/decisions.md`.
- Never propose loosening specs or reviews to go faster. When speed matters, write a sharper spec or plan a smaller round.

## Decisions

- `docs/decisions.md` is append-only. Write each decision as soon as it is made, never at the end of a session.
- When a decision changes an earlier one, the new entry must give:
  - the earlier entry's title and date
  - what the earlier entry said, and why
  - what changed
  - the new decision, and why
  - the cost accepted
  - the options rejected
- Put each decision on every ticket it affects, as a comment naming the decisions entry.
- The facts behind a decision, such as an AI service's terms or a price, go in the entry with links, so the question isn't reopened later.
- Before planning anything that removes or replaces existing behaviour, list what would go and get Stephen's yes first.

## Building a round

- Build every ticket in the round, with one branch from `main` and one commit per ticket.
- Test as you go:
  - run the host tests for each ticket
  - run the simulator flow tests
  - screenshot each changed screen in light and dark mode, and check it against the approved mock-up
- Don't stop after each ticket to report or ask for a push. Stop only:
  - at the end of the round
  - at an error you can't get past
  - for a decision only Stephen can make

  While a ticket waits on Stephen, build the next one.
- After each ticket, reprint the round's ticket table (number, what it does, status), with the same rows in the same order every time.
- Give Stephen only the tasks that belong to the current round. A task for a later round goes on its ticket and waits.
- Steps Stephen must do himself, such as App Store Connect, the Firebase console or opening accounts, get numbered, click-by-click instructions with the exact button names and links.

## Git and release

- In an app repo nothing deploys from `main`: TestFlight is the release step. So there are no pull requests. Merge each tested branch into `main` locally, then give Stephen the one-line push command, also copied to the clipboard with `pbcopy`. Claude never pushes.
- Never commit straight to `main`. Never base a branch on another branch that hasn't been merged.
- Each round ends with one TestFlight build and one phone test script. The script says which simulator checks were done. It covers only what a simulator can't check: notifications, real sign-in, install and reinstall, audio, and how the app feels on a real phone.

## Phone test findings

- While Stephen tests, log each finding as its own GitHub issue, with the build's label and a screenshot. Don't fix anything on the spot.
- When testing ends, fix the findings without asking first. Stephen's rule is "you find it, you fix it". The exception is a finding that needs a real product decision: ask one question about it, with a recommendation.

## Launch plan page

Each project has one private launch plan page. The `launch-plan` skill (`~/.claude/skills/launch-plan`) builds it from the GitHub board.
- After bootstrap, set it up with `/launch-plan setup`.
- At the end of each round, run `/launch-plan time <round>`. It measures Claude's working time and the time spent waiting for Stephen.
- Use those measured times for later estimates.

## Words

- Agree one name for each thing, and put it in `docs/glossary.md`. Use the same word in code, app text, tickets and specs.
- No shorthand. Write the plain meaning every time, unless the term is in the glossary or Stephen coined it.

## Asking versus deciding

Claude decides:
- which file something goes in
- naming and structure
- which existing component to reuse
- Riverpod and Drift patterns
- packages within the decided stack

Claude asks Stephen:
- what a feature should do
- what it should look like
- which of two approaches to take, when the user would notice the difference
- anything that commits a person, a date or money

Ask one question at a time, never a list. Never ask Stephen a fact Claude can check for itself.

## Start and end of every session

At the start, read this file (`~/Developer/flutter_template/processes/CLAUDE.md`, the master copy), then the project `CLAUDE.md`, `docs/STATUS.md` and `docs/decisions.md`, then the current round on the launch plan.

At the end:
- update `docs/STATUS.md` with the current state, blockers and next step
- check every decision is in `docs/decisions.md`
- give Stephen the push command for anything committed

## Updating the template

This process and the template apply to Stephen's personal app projects only. Never apply them to work projects, and never copy files, decisions or process between personal and work projects in either direction.

`flutter_template/processes/` and `PRODUCT_OWNER_PLAYBOOK.md` are the master copy for every personal app. Apps keep no copy of their own and read this one at the start of every session, so a change here applies to all apps from their next session.

When a project teaches something every project should follow, propose the change to Stephen. If he agrees, update `flutter_template` on a branch, commit, and give him the push command. If the change needs work in apps already in progress (a new docs file, say), list those apps for Stephen.
