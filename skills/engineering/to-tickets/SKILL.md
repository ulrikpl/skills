---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching. Name the spec and every ticket with the standard technical term for what is built (for example "OIDC sign-in for GitHub Actions", "terraform apply to dev on merge", "budget kill switch"), not with everyday words. Domain words come from the glossary; technical things keep their technical names.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 3a. Check for contradictions

Before the quiz, read every drafted ticket in full (what it delivers and its acceptance criteria) and check it:

- **Against itself**: no two statements that cannot both be true, for example a rule for "both samples" that one sample's own description makes impossible.
- **Against the spec**: nothing goes against the spec, and every "as the spec says" pointer names a section the spec has.
- **Against the other tickets**: no two tickets state the same thing differently, and no ticket relies on something made only by a ticket that does not block it.

Fix each contradiction in the ticket text: take the reading the spec supports and say in the ticket which reading it is. Only when the spec does not decide, ask the user one plain question. Run the check again on the final ticket text right before publishing in step 5.

### 3b. Check the size of each ticket

Every ticket costs a fixed amount to run, whatever its size: on the user's workflow cockpit about 3 USD and an hour (plan, plan review, build, code review, live checks, PR checks), also when it changes one word. Before the quiz, judge how big each drafted ticket's change is:

- **A change of a few lines** (one value, one word, one style) is never a ticket of its own. Fold it into the drafted ticket that changes the same area. When no ticket changes that area and the change is only cosmetic, drop it and say in the quiz that you dropped it.
- **Several small items** go into one ticket together.
- **A tiny change that really must ship alone:** warn the user in one plain line in the quiz ("This ticket only changes <what>; its run costs about 3 USD and an hour.") and publish it only on their yes.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work
- **Size and cost**: roughly how big the change is (a few lines, one file, several files) and what its run costs: about 3 USD and an hour as a floor, more for larger work

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. **How** depends on the tracker `/setup-matt-pocock-skills` configured; the tickets are the same either way, only the shape of the blocking edges changes:

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Use the platform's native blocking relationship where it has one, and always also write each ticket's "Blocked by" section to match those links, so a person or agent reading the ticket sees what it waits for. If the source was an existing issue, make each ticket its sub-issue (tracker doc's operation). Apply the `ready-for-agent` triage label unless instructed otherwise; the tickets are agent-grabbable by construction. Also label each ticket with its parallel group: `parallel-1` for tickets with no blockers, `parallel-2` for tickets whose blockers are all in `parallel-1`, and so on (group = longest blocker chain + 1). Tickets with the same label can run at the same time. Create a missing label once. Show the group next to each ticket in the quiz in step 4.

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

</local-ticket-template>

<issue-template>

## Parent

A reference to the parent issue on the tracker (if the source was an existing issue, otherwise omit this section).

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Always write this section, also when blockers were set as native edges: it must name exactly the tickets those links name.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
