---
name: protect-scope
description: Draw a hard scope line around a project, ticket, spec or diff, then cut everything past it.
disable-model-invocation: true
argument-hint: [ticket, spec, project or branch]
---

# Protect scope

Call the Skill tool with `worse-is-better` first. It defines the scope block, the necessity test, the floor and the score used here.

The target is the argument if given, else what this conversation is about.

## 1. Draw the line

Read the target and whatever it links to: parent, sub-issues, diff. Draft the scope block yourself, as a senior engineer with a deadline and no AI would: the smallest result that solves the problem. Fill **Not doing** with the extras this work is most likely to attract.

Show the block and ask me to correct it. Look up facts yourself, and put any decision that is really mine in the same message, with your recommendation.

**Done when:** I have approved the block.

## 2. Propose cuts

Run every item in the target through the necessity test: each ticket, acceptance criterion, user story, module, option and test. Then look for a simpler approach to the whole thing, including no code at all.

Show one numbered list, biggest saving first:

- **Simpler approach**, if there is one: what it is and what it gives up.
- **Cut**: the item, and why it fails the test.
- **Merge**: tickets that are really one piece of work.
- **Shrink**: an item that stays, with less in it.

End with the before and after: tickets for a plan, surface added for code. If nothing should go, say so.

**Done when:** every item is accounted for as kept or on the list, and I have answered the list.

## 3. Apply

Make exactly the changes I approved. Put the scope block at the top of the spec, parent issue or ticket, with the approved cuts under **Not doing**. When the work has no such place, keep the block in this conversation and put it in the PR description.

For code, get the tests passing again and compare the score before and after.

**Done when:** the target matches the block. Report the before and after, and anything I vetoed.
