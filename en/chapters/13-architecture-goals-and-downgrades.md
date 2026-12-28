# Chapter 13 · Architecture Goals and Architecture Downgrades

## The problem

A big feature gets split into several specs, done one at a time. Each spec's design makes sense on its own, and each passed review; put them together, and the architecture has forked.

The author's project had a trading engine topic: backtesting, the daily ledger and intraday live running, three paths sharing one pipeline of "emit intent → approve → match → write back positions". After several specs had been done, on 2026-12-09 it and another topic each got an architecture review, which found:

- The ledger had started its own orchestration instead of going through the engine's single entry point;
- Each of the three drivers assembled the data fed to the decision function by itself, so the same thing existed three times;
- Every new kind of strategy added to the engine meant changing the main flow again;
- In the other topic, to fit the order of merging back into the main branch, a piece of code had been copied.

None of this was visible from the local design of any one spec. Several specs were set up afterwards just to pull these back.

Looking back, there were three reasons:

1. **The topic's goals were written as slogans.** "A unified engine", "only one copy of the decision logic": not one of them could be judged right or wrong against the repo, and none had a guard.
2. **Each spec recommended whatever meant "the least change in this spec".** "Byte-for-byte unchanged", "beyond the intent of this spec, not done here", "copy it for now, pull it back after merging": the reasons were all cost, and each looked reasonable on its own.
3. **These concessions were approved mixed in with the recommendations.** When asking for approval, dozens of questions got squeezed into one line, "all as recommended", and the human couldn't see in full which items were trading architecture for schedule. In the project owner's words: "Anything that downgrades the architecture because of cost, I want to confirm explicitly... it can't be mixed in with the suggestions; I often don't see it all."

## The idea

- **Write the optimal design first, then downgrade for cost.** A design starts free of the current state and says how the thing should be done; only then is cost counted. Every concession made for cost is an **architecture downgrade**, which the human confirms item by item. Cost can be a reason to downgrade; it can't be a reason not to write the optimal design.
- **What gets downgraded is the architecture; cost is the reason.** Hence "architecture downgrade", not "cost downgrade".
- **Architecture goals must be judgeable, and guards follow the goals.** Whatever can be written as a machine guard becomes an engineering contract with a guard test (Chapter 9); what can't yet is explicitly marked "text only", with a note on how to check it during a health check.
- **What is owed gets registered, and what is registered has someone to collect it, by a deadline.** A goal that wasn't upheld goes into architecture debt; debt without "who collects it" and "by when at the latest" may not be registered.
- **What can't be seen locally gets a periodic look at the whole.** After several specs have merged back, send independent reviewers to check the main branch's code against the goals.

## In practice

### Architecture goals: write them by the four questions

A topic's goals come in two parts, both required and both numbered:

- **Product goals** `G1`, `G2`…: what the user gets, and what counts as success.
- **Architecture goals** `AG1`, `AG2`…: the few things this topic must uphold architecturally, each written as a statement that can be judged right or wrong against the repo.

Architecture goals answer four questions one by one; where one doesn't apply, write "not applicable" and why, and don't leave it blank:

| Question | What it asks | An example of a good one |
|---|---|---|
| Single entry point | Which things may only be done through which one entry point | Account state advances only through the engine's step; product code outside the engine directory doesn't call the low-level functions directly |
| Only one copy | Which logic, rules and data may exist only once, and who owns them | "Whether to evaluate at this point in time, and what the verdict is" is computed by one pure function; each driver only provides a data view and doesn't assemble its own |
| Extension mechanism | When a kind of strategy, driver or consumer is added later, what gets added and what may not be changed | Adding a buy/sell strategy means registering a rule, without changing the engine's steps |
| Dependency direction | Which directory may not import which | The engine doesn't import any driver directory |

Write them as one table, with the guards placed alongside the goals:

```markdown
| No. | Goal | Guard (contract path) | Status |
|---|---|---|---|
| AG1 | Account state advances only through the engine entry point `step()`; no direct calls to low-level functions from outside the engine directory | `contracts/engine-entry.md` | With an allowlist of existing violations |
| AG2 | The engine doesn't import driver directories | `engine/__tests__/deps.guard.test.ts` | In place |
| AG3 | Point-in-time kinds are defined in only one place | — | Text only: during a health check, grep for where the point-in-time enum is defined |
```

There are only three statuses: in place, with an allowlist of existing violations, and text only. For a goal that doesn't hold today, the guard goes in first with an allowlist of existing violations, and the allowlist only shrinks. A contract written for an architecture goal isn't bound by the "add only after it's happened twice" limit (Chapter 4): the price of getting this kind of thing wrong once is a round of refactoring.

**Goals are written not only on topics but also on modules.** Long-lived modules (ones that don't end with any topic) each get a section in one living doc: directories, architecture goals (`M1`, `M2`…), each one's guard, uncollected debt, and sources. When a topic touches these modules, its table says "carries over M<n> of <module>" rather than rewriting it; goals newly set by the topic that must be upheld long-term are written into this living doc in the same commit.

### The end-state map

A topic split into more than two specs that also has architecture goals draws one diagram in its overall design: the module architecture once everything is done. Boxes are directories and entry points (drivers, engine, consumers, storage), lines show who calls whom, where decisions live and which way data flows, and the key boxes and lines are marked with the numbers of the goals they uphold.

```mermaid
flowchart LR
  subgraph Drivers
    BT[Backtest driver]
    LD[Ledger driver]
    LV[Intraday driver]
  end
  F["Decision facts (one pure function) · AG2"]
  E["Engine entry step() · AG1"]
  J[(Journal)]
  BT & LD & LV -- data view --> F
  BT & LD & LV --> E
  F --> E
  E --> J
```

The diagram is only a way of drawing the goals table; where they conflict, the table wins. Whichever spec changes a directory, an entry point or a dependency direction updates the diagram in the same change. Had the topic above had this diagram from the start, "the ledger goes around the entry point" and "three drivers each assemble their own" would have been a crooked line on it while the first spec was being drawn.

### The three blocks of a design: optimal design, architecture downgrades, adopted design

In a design (the technical design in Tier C, or "Approach and steps" in Tier B), the approach part is always split into three blocks, in an order that may not change:

1. **Optimal design**: how this should be done, without considering migration effort, schedule or existing code.
2. **Architecture downgrades**: one row for every concession relative to the optimal design; write "none" if there are none.
3. **Adopted design**: the optimal design minus the confirmed architecture downgrades.

**What counts as an architecture downgrade**: both conditions must hold.

- An approach is rejected, or something is put off until later, **and the reason is cost**: a migration or backfill is needed, the change is large, schedule, a dependency on merge order, other specs would have to be touched, byte-for-byte unchanged can't be achieved;
- and the thing **touches** an architecture goal of the topic or module, a statement in the overall design, or a data model or interface shape newly set by this spec.

If the reason isn't cost (it can't be done, it conflicts with the requirements, it measured worse), write the reason for rejection as usual; it isn't a downgrade. A "won't do" that only draws the scope and touches none of the above doesn't count either.

The downgrade table looks like this:

```markdown
| No. | What is downgraded (optimal approach → current approach) | Cost saved | Which goal it touches | Consequence (what has to change to pull it back later) | When to collect (architecture debt no.) | User confirmation |
|---|---|---|---|---|---|---|
| C1 | Ledger goes through the engine entry point → ledger keeps its own orchestration for now | No backfill of the historical ledger | AG1 | Two orchestrations coexist; pulling it back requires recomputing the whole ledger | A3 | Pending |
```

The "User confirmation" column takes only two kinds of value: `Pending`, or `date "the human's own words"`, filled in by the agent on the human's behalf after the human has answered item by item.

**A change with a downgrade is reported first, whatever its tier.** If an architecture downgrade shows up in the "Fix" line of the four-line report given at tiering (Chapter 5), then even a Tier A change isn't made directly: report first and wait for the human to answer item by item. Tier A has no files, so the human's answer goes into an "Architecture downgrade" line in the commit message.

### Architecture impact: the first section of the design

The downgrade table alone isn't enough: what the author doesn't feel is a concession doesn't get registered. So the **first section** of a design is always "Architecture impact", written before anything else:

- First list which modules are touched.
- For a module with written goals, go through them one by one: upheld (and how), not involved, or not upheld; for one without written goals, answer each of the four questions in a sentence.
- What isn't upheld goes into architecture debt; if the reason is cost, it also goes into the downgrade table.

A PRD doesn't write this section (a PRD only settles user-visible rules, Chapter 6); everything else at Tier B and above does. A small ticket that has gone through the four questions and the change conditions below without hitting any may be shortened to one sentence: "Not involved; none of the four questions or change conditions apply".

**Architecture changes get a separate table.** A downgrade is "falling short of optimal to save cost"; there is another kind, "the architecture was going to be changed this time anyway". Hitting any one of these makes it an architecture change:

1. A new entry point is opened;
2. A second copy of the same logic appears;
3. A dependency runs the wrong way;
4. An existing architecture goal is changed or removed.

Doing something by a registered extension mechanism (say, "adding a driver" is already a registered way to extend) doesn't count as opening a new entry point; write "upholds M<n>".

The change table comes right after "Architecture impact", on its own, not merged with the downgrade table. **As soon as the first one is written down, stop and report it to the human**, and carry on only after the human decides: if it's reported only once the whole document is written and the human disagrees, the whole thing has to be redone. When the same thing is both a change and has cost as its reason, it gets a row in each table.

### Asking for approval: the two tables go first, answered item by item

When asking for approval, the architecture change table and the architecture downgrade table each form a block of their own, placed at the very front of the request, changes first and downgrades after. One question per row, and the human answers item by item. Blanket replies such as "all as recommended" or "change everything as suggested" **don't cover** these two tables.

- If the human rejects a downgrade, change it back to the optimal approach and ask for approval again;
- If the human rejects a change, remove it and redesign, update "Architecture impact" and the optimal design, and ask for approval again;
- When another session relays the request for approval (such as a coordinating session overseeing several specs), it carries these two tables over unchanged, without folding them into "as recommended".

### Machine gate: it checks only the confirmation column

The spec's structure lint (Chapter 5) gets one more error: an approved or started ticket must have the three subsections "Optimal design", "Architecture downgrades" and "Adopted design" in its approach, in the right order; the "Architecture downgrades" subsection either begins with "none", or every `C<n>` row has a confirmation column in the format `date "the human's own words"`. Anything still `Pending` is blocked.

There are two things it **can't stop**, and the spec rules say so:

- The author not registering a concession as a downgrade. This relies on writing "Architecture impact" item by item, the self-check list and review.
- Whether the "human's own words" are real. This relies on the Log section and the human's review.

The change table has no machine check; it relies on self-check and review.

### Architecture debt and architecture health checks

**Architecture debt** is a section in the topic README:

```markdown
| # | Debt (which goal isn't upheld, and how it's done now) | Which spec ran it up, from which decision | Who collects it | Collect by | Status |
```

"Who collects it" names a specific spec; if that spec doesn't exist yet, write "to be set up", with the latest date for setting it up in the same cell. A row missing either column may not be registered. For a ticket without a topic (a standalone Tier B, an engineering task) that touches a module goal, the debt goes into the ticket's own risk section, and at completion is written back to "uncollected debt" in the module's section.

**Architecture health check**: after a topic's 3rd, 6th, 9th… spec has merged back into the main branch, or when a new kind of driver, entry point or consumer is about to be added, before that spec's design is handed to the human for review, whichever comes first. On reaching such a point, stop and tell the human "we've reached a health check point"; run it only if the human says so, and if they say skip, record their words in one line.

It is done by two independent reviewers, read-only, sent out at the same time, without the context from writing (Chapter 7):

| Track | What it gets | What it looks for |
|---|---|---|
| Against the goals | The code on the main branch, the topic's architecture goals and overall design | Places where they aren't upheld, with file and line |
| Unregistered concessions | Each spec's downgrade table, decision register and "won't do" items | Concessions made for cost and not registered as a downgrade or debt; historical decisions that can't be traced are marked "cannot verify", not treated as fine |

The same method also works on a module without a topic (a module-level architecture review), run only when the human names it: first write down the module's boundary (which directories it has, which entry points come in from outside); where there are no written goals, map out the source by the four questions, and list suggestions for what goals to set separately as "suggestions", not judging right or wrong against them as if they were existing constraints. For the review dimensions, see "Choose review dimensions by what is being reviewed" in Chapter 7.

## Costs and when it applies

- Every design gets two more parts (architecture impact, the three-block approach), and every request for approval two more tables. A small ticket that hits none of the four questions writes just one sentence.
- Someone has to set the architecture goals and guards first. There's no need to write them all at the start: write them for the one or two modules changed most often and most likely to fork, and fill in the rest when the first fork happens.
- It suits projects with a shared core that several specs will change again and again. For one-off scripts and small standalone pages, the four questions are basically all "not applicable".
- The machine gate can only check that "everything registered has been confirmed", not that "everything that should be registered has been". The latter relies on the order of writing (architecture impact first), review and health checks.

## Pitfalls we hit

### Each spec was reasonable, and together they forked

This is the topic from the start of the chapter. Every spec's design had its reasons: "byte-for-byte unchanged is safer", "the change is large, leave it to a later spec", "the merge order doesn't work out, copy it for now". Each of these recommendations was right on its own; mixed into dozens of recommendations and approved together, the human couldn't see which ones were trading architecture for schedule. The result was several specs set up afterwards to pull things back.

**Fix**: everything in this chapter: goals that can be judged, with guards; the optimal design first; downgrades listed separately, confirmed item by item, with the confirmation column machine-checked; the end-state map; periodic health checks.

### Only downgrades were registered, and "the architecture was going to change anyway" was missed

Two weeks after the downgrade table went live, the "architecture change" table was added (2026-12-25). The downgrade table only covers "falling short of optimal to save cost"; when a design deliberately opens a new entry point or adds a second copy of the same logic, the author doesn't feel it's a concession, so it isn't registered as a downgrade and isn't listed separately when asking for approval. In the project owner's words: "Tier B and above should all consider architecture; anything that goes beyond the architecture and needs it changed has to be reported."

**Fix**: the first section of a design is always "Architecture impact"; whatever hits one of the four change conditions is listed in its own table, and as soon as the first one is written, stop and report it.
