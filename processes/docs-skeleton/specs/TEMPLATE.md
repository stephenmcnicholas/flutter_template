# Spec: <feature> (#<issue>)

Status: draft | approved by Stephen, <date>

How to use: copy this file to `docs/specs/<yyyy-mm-dd>-<short-name>.md`. Claude asks Stephen one decision at a time, recommending an answer for each, until no decision is open, then fills in the sections. If the feature changes a screen, Stephen approves a mock-up before the spec is approved. Save its screenshot in `docs/specs/mockups/` and link it below. No code is written until the Status line says approved.

## Problem

Who has the problem, and the evidence: the brief, reviews of competing apps, phone test findings, numbers.

## Decisions

Each open question and its answer, marked "Agreed by Stephen, <date>". Copy each one to `docs/decisions.md` as it is agreed. Any decision that replaces an earlier one names that entry.

## Existing behaviour this changes or removes

List it, or write "None". Anything listed needs Stephen's yes before the spec is approved.

## Mock-ups

Link to the approved mock-up and its screenshot, or "No screen changes".

## Journeys

The user journeys the feature must pass, step by step, from the user's side. They become the simulator flow tests, and the phone test script for anything a simulator can't check.

## Out of scope

What we are deliberately not doing.

## Tickets

Small tickets, in build order. For each, give one acceptance line, and say whether it is easy or hard to undo.
