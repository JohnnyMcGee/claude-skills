---
name: worse-is-better
description: Worse is Better — decide what to leave out. Use when triaging review feedback, choosing which tests to write, or about to add something the request didn't ask for.
---

# Worse is Better

Ship the simple solution to the immediate problem. **Code is a liability**: someone reviews, tests, merges and maintains every line, and every later reader pays for it again. That it takes you minutes to write changes none of that.

## The scope line

Judge work against the **scope block** at the top of the spec, parent issue or ticket:

```markdown
## Scope

**Problem:** one sentence.

**Done when:**
- one to three outcomes someone can observe

**Not doing:**
- a tempting thing we rejected — why
```

If there is none, derive one from the request and state it before you start.

## The necessity test

Work is **out by default**. It is in only when leaving it out either:

- makes a **Done when** outcome fail, or
- causes a **concrete harm** you can name, that is likely in this system today.

The burden of proof is on adding. An argument resting on "could", "might" or "in future" has not met it. Apply the test to each edge case, test, abstraction, option, ticket and review comment. Something already under **Not doing** is settled.

What the human explicitly asked for is in, including acceptance criteria and the repo's written rules. If you think it fails the test, propose the cut and keep building it until they agree.

**The floor** is never traded for simplicity: security holes, data loss or corruption, and breaking behavior that already works. A floor harm still needs a realistic path to happening, shown by a repro.

## Repro

A claim that code is broken or exploitable earns a change once you have **run the real code and watched it fail**. Reading the code is not a repro.

1. Apply the necessity test first, assuming the claim is true. If it would be out anyway, stop there.
2. Reproduce it in the running app on a local dev server, or with a failing test at a public interface. Use input a real user or caller could send; a state only a mock can reach doesn't count. Work only against local environments and local data.
3. For races and timing bugs, make a real attempt: loop it, or add a delay.

For a claim that passed step 1:

| Outcome | Action |
|---|---|
| It fails | Fix it, with the smallest change that makes the repro pass. |
| It doesn't fail | No change. Report what you tried, in one line. |
| It can't be run here | No change. Name the physical limitation (needs an iPhone, needs the vendor's production system) and flag it for the human, floor harms first. Slow or tedious is not a limitation. |

This governs claims about behavior. A wrong name in a doc or a failing CI check is already its own evidence.

## The simplest version

Once the work passes its tests, make one pass to shrink it: reuse what exists, inline what has one caller and no meaning of its own, delete what no outcome needs. Keep it readable; terse is not simple.

Then count the **surface added**: net lines, files, public functions and types, dependencies, config options and flags; for a plan, tickets. Each one passes the necessity test or goes.

When choosing between two versions of the same change, take the lower **score**: total cyclomatic complexity + lines ÷ 10, over the changed non-test files. Every function costs at least 1, so splitting is never free; keep each new function at 15 or below, so cramming isn't either. The score compares versions of one change and means nothing across tasks. It never decides what gets built, and readability breaks a near tie.

```bash
# Run in each version; pass the same non-test source files (not SQL, which lizard can't read)
score() {
  local ccn nloc
  ccn=$(uvx lizard --csv "$@" | awk -F, '{s+=$2} END {print s+0}')
  nloc=$(uvx lizard "$@" | tail -1 | awk '{print $1}')
  awk -v c="$ccn" -v n="$nloc" 'BEGIN {printf "score %.1f (complexity %d, lines %d)\n", c+n/10, c, n}'
}
```

Report tests as a separate line count. One test per outcome or reproduced failure is the default.

## Cuts

List what you left out in your report, one line each with the reason, closest calls first. The human decides what becomes a ticket; if a cut matters, it will come up again.
