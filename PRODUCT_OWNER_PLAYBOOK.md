# Product owner playbook

Stephen's guide to building an app with Claude Code from this template. Read it when you start a project, and again whenever the process feels slow. Claude's side of the same process is in `processes/CLAUDE.md`.

Updated on 11 Dec 2026. The time now goes up front, on defining the product and approving mock-ups, because building is cheap once the decisions are made. Revizwiz showed what happens otherwise: it built fast, and ended up in the App Store with no agreed product.

---

## Your role

**You own:** what to build, why it matters, what it looks like, what good looks like, what each milestone includes, and the phone tests.

**Claude owns:** every technical decision, all building, testing and debugging, and preparing releases.

If it's about what the user experiences or why the product is worth having, it's yours. If it's about how to build it, it's Claude's.

---

## Starting a new project

1. **Check the idea.** In `~/Developer/appIdeas`, run the demand check, then the deep dive. Decide to build, park it or drop it. Only an idea whose brief says "Decision: build" goes further.
2. **Open Claude Code in `flutter_template`** and say which idea you're building. Claude copies the template into a new folder and brings the brief with it.
3. **Answer the product questions.** Claude asks one at a time, each with a recommendation. Expect 20 to 40 minutes. This is where the scope gets fixed, so don't skip it.
4. **Do the console steps Claude gives you.** These are Firebase, the App Store Connect app record and the GitHub board, given as click-by-click steps.
5. **Plan the first milestone.** Claude asks about the goal and its limits, then proposes rounds. You approve each round's aim.
6. **Approve specs and mock-ups** for the first round. Then Claude builds the whole round without stopping.

---

## How a round runs, from your side

| When | What you do | About how long |
|---|---|---|
| Before the round | Answer spec questions, one at a time. Approve the mock-ups. | 15 to 45 minutes |
| During the round | Nothing, unless Claude stops for a decision only you can make. | |
| End of the round | Paste the push command. Install the TestFlight build. Follow the phone test script. | 15 to 30 minutes |
| After the test | Describe what was wrong. Claude logs each finding as an issue, and fixes them in the next round. | 5 minutes |

The phone test script lists only what a simulator can't show: notifications, real sign-in, install and reinstall, audio, and how it feels in your hand. Claude has already checked every screen on the simulator against the mock-ups.

---

## Briefing a feature

Tell Claude:
- **What** the feature does, in user terms ("a user can add a meal by taking a photo")
- **Why** it matters (the problem it solves)
- **What good looks like** (how you'll know it's done)

Don't tell Claude how to build it, which files to change or which packages to use. If you find yourself describing how to build it, stop: that's Claude's side.

---

## Giving feedback

Describe what's wrong with the **outcome**, not how to fix it.

Good: "When I tap Add, nothing happens."
Good: "The list looks cluttered. The spacing feels too tight."
Good: "This isn't what the spec says. I wanted X."

Not good: "Change the padding to 16."
Not good: "Use a different widget here."

---

## Scoping a milestone

For each feature, ask:

> "If this feature isn't in this milestone, can users still get the main value from the app?"

If they can't, it's in. If they can, it waits for a later milestone. Every feature you add delays the launch.

---

## What not to do

**Don't jump ahead.** If you think of a new feature mid-round, tell Claude to raise a ticket for it. It goes into a later round, not the current one.

**Don't skip the spec to save time.** Every hour saved there comes back later as rework. When you're in a hurry, ask for a smaller round instead.

**Don't give technical instructions.** If you're unhappy with something, describe the outcome you're unhappy with.

**Don't re-explain what's already written down.** The project `CLAUDE.md`, `docs/decisions.md` and the glossary exist so you never repeat yourself. If Claude contradicts them, point to the entry.

---

## When to push back on Claude

Push back when:
- the build seems more complicated than the problem needs
- Claude adds something you didn't ask for, or the spec rules out
- the result goes against what the product is for, even if it is technically correct
- Claude uses a word you don't recognise. Ask what it means. It should either be in the glossary or written out in plain words.
- Claude stops mid-round for something that isn't a decision

Don't push back on technical choices, internal names or code structure.

---

## Keeping the system healthy

At the end of each milestone, spend 15 minutes with Claude asking: "What should go back into flutter_template?" Anything worth keeping gets added here or to `processes/CLAUDE.md`. That way each project starts from the best version of the process.
