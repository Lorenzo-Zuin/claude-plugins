---
name: performance-optimization
description: Find, measure and fix slowness in any project (app, web, API, database, jobs). Use for "it's slow", performance audits, slow startup, lists or queries, heavy bundles, long waits, load and scaling.
---

# Performance optimization

Find what really costs time, fix it without changing what the user sees, and prove the gain with the same measurement before and after.

The examples come from a real audit and its fixes on one product (mobile app, web console, Postgres backend). They show what a cause looks like and how large it can be. They are not targets, and your project will have different numbers.

## Rules that hold throughout

1. **Measure before you fix.** Reading code finds suspects, not culprits. If the measurement clears a suspect, drop it and write down why, so nobody opens it again.
2. **Label every claim**: *measured* (you ran it, here is the number), *read in the code* (it is so, effect not measured), or *hypothesis* (with the way to measure it). Never let one pass for another.
3. **Same answer, faster.** A fix must return the same rows, numbers and permissions. Prove it by comparing outputs, not by reasoning.
4. **Never trade away correctness, security or privacy for speed**: access rules, audit logs, session checks, limits checked before spending, short-lived signed links. If one of them is the cost, make the work around it cheaper and leave the guarantee.
5. **Product choices belong to the user**: how fresh data must be, whether notifications are grouped, what to drop from a screen, paying for a larger server. Bring the options with their cost.
6. **Work on local or test systems.** Read production only with the user's permission, with one targeted read. Never run a load test against production or a paid provider unless the user asks for exactly that.

If the user asked for an analysis, stop at the ranked report. If they asked to make it faster, go on to the fixes.

## 1. Frame the problem

- Get the symptom in concrete terms: which action, which device, how much data, since when, how slow, how often. "Slow with 60 items, fast with 1" already points at the cause.
- Read the project's rules, architecture decisions and earlier performance work. Do not propose again what was tried and rejected, or what contradicts a stated invariant (for example "totals are always derived, never stored").
- List the paths users feel most: open the app, come back to it, main list, search, detail, save, anything that says "processing". Add the costs nobody sees: scheduled jobs, polling, download size.
- Agree on a threshold where one matters ("1 second at the 95th percentile with 50 people active"). Without it, "fast enough" has no meaning.

## 2. Take a baseline

Measure before touching the code, and keep the scripts: the "after" must use the same ones.

**Prefer counts to times.** Requests, bytes, rows read, function calls, rows mounted, re-renders and modules loaded are stable on any machine and can go into a test. Times prove that the user benefits. Collect both.

**Use realistic volume.** Many defects are invisible on development data. Create synthetic data along two separate axes, because they expose different defects:
- one user with a lot of data (thousands of rows, a long history);
- many *other* users, with the same small user reading. If that read slows down, its cost depends on strangers.

**Make the times trustworthy:**
- Use a release build and never a development one, except to compare variants with each other.
- Take the median of at least 3 to 5 runs and report the spread. If the spread is larger than the gain, you have no result.
- Nothing else may run on the machine: a parallel build spoils the numbers.
- Record conditions: device, network, data, commit, cold or warm cache.
- Emulators, throttled browsers and cloud containers are good for ratios, not for absolute times.
- Measure as an ordinary user. An administrator, a brand-new account or a pending notice can take a slower path that most people never see. Measure the special cases separately, such as the first start with an expired session.
- Try a slow network too. Fixes that remove round trips show little on a local one.
- Make the test server behave like the real one (HTTP version, compression, cache headers). An HTTP/1.1 test server penalizes many small files that HTTP/2 handles well.
- Measure up to **what the user sees**, not to the first internal marker. In one case the first render was logged at 0.7 s while a video showed the screen at about 4 s. Check also what your tool adds: screen recording slows an emulator down.
- Check where the clock starts. A marker set after the modules load does not see the cost of loading them.

**Tools by layer** (use what the project has):

| Layer | Look at |
|---|---|
| Database | query statistics, execution plans with real parameters, plans of statements *inside* functions, index use, scheduled job history |
| API and jobs | round trips per request, sequential awaits, queue time against run time, cold start |
| Web | network waterfall with throttling, bundle composition from source maps, second visit, UI profiler |
| Mobile | cold and warm start, requests per action from the gateway log, frame statistics, memory after visiting all screens, bundle composition |
| Whole system | load test in steps with processor, memory, restarts and errors |

## 3. Hunt for causes

Go through the layers the project has. For each pattern: how to spot it, the fix, and the trap.

### Database

- **Access rule or filter evaluated for every row of everyone.** A row-level policy or a condition that calls a function with the row as argument runs on the whole table. Spot it by adding thousands of other users and repeating a small read. Fix: compute the set of visible ids once per statement and test membership, with an index on the column. *Example: with 10,000 more users, 9 s became 1 ms, same rows.* Trap: this is a security change. Test isolation for reads and writes, and compare old and new rule user by user.
- **A cheap function called thousands of times.** The query looks slow as a whole, and only the plan shows a small function with thousands of loops. A planner may inline a subquery you meant to run once. Fix: force a single evaluation (a materialized CTE, a variable) or replace the call with a join. *Example: about 5,300 calls became one, 0.7 s became 0.04 s.* Check sibling queries of the same shape.
- **N+1, also in the client.** One query per row, per group or per account. Fix: one query for the set. *Example: 8 identical reads at startup, one per workspace, became one.* Trap: the combined answer may exceed the API's row limit and be cut silently; handle that case.
- **Job that recomputes everything on every tick.** Fix in order: narrow the query to rows that can matter, use one query instead of one per item, then process only what changed, with a rare full pass as a safety net. *Example: 9.1 s became 0.4 s just by narrowing the query and making its helper function cheaper.*
- **Missing, duplicate and unused indexes.** Add them on foreign keys of growing tables and on columns used by access rules. Remove exact duplicates and prefixes of another index. Do not remove "unused" ones on the evidence of a system with little traffic.
- **A large share of database time is not a problem by itself.** 60% of a few seconds a day means there is little traffic. Look at absolute cost and at how it grows.

### Network and data loading

- **Waterfall.** Requests that wait for each other without needing to: code, then session, then profile, then page data. Draw the dependencies, then start independent reads together and as early as possible (route loaders, preloading, preconnect). Trap: some order is deliberate, such as authorization or limits before reading data. Keep it, and judge parallel results in the original order so that errors stay the same.
- **Pagination that downloads again.** Asking for 100, 200, 300 rows downloads 600 to show 300. Fix: a cursor, with a tie-breaker column for equal sort values. Trap: decide how loaded pages update after a write; an edited item can move to another page.
- **Refresh of everything on every return or focus.** Fix: refresh what is on screen, mark the rest stale and read it when it comes into view, and skip the refresh after a very short absence. *Example: returning after 5 s went from 58 requests to 0.* Trap: something still in progress must refresh anyway, or the screen stays on "processing".
- **Same read from several components.** Share the request in flight and the cached result under one key. Trap: do not skip the read on mount for all keys; some screens need fresh data.
- **Polling out of view, or more often than the data changes.** Stop it when hidden, match the interval to the source, and merge several small polls into one.
- **Files downloaded again.** Hashed assets need long cache headers; read the headers from the real site, because documentation and real configuration can differ. Signed URLs that change at every request defeat the image cache: sign in one batch and reuse the link while it is valid, without extending its life.
- **Superseded requests that keep running.** Cancel the previous search when a new one starts.
- **Large images shown small.** Store or request a thumbnail; count its side effects on quotas, deletion and export.

### Startup and bundle

- **Everything loaded for everyone.** Weigh the bundle by package and look for: all languages, texts of other products, server-only code reached through a single package entry point, animations or data embedded as code, web-only branches in a native app. Fix: split by route and language, keep large assets as files, load rare modules at first use. *Examples: initial texts 894 kB to 72 kB; mobile bundle 25 MB to 13 MB.* Traps: no frame with missing texts; modules that register something when loaded must stay at the start; merging small chunks can *increase* the initial download, so measure it.
- **Waiting for the network when a local copy exists.** Open on the saved copy and refresh underneath. Trap: check each case where the copy must not be enough: another user, deleted account, new terms to accept, lost access, app lock.
- **Smaller does not mean faster to start.** In the same project, halving the bundle and loading almost a third fewer modules made **no readable difference** to startup time on a fast network. It did cut memory and update size. Say which benefit you measured, and look for the startup cost with a trace instead of assuming it.

### Interface

- **Long lists rendered whole**, or virtualized by large groups. Use one list item per row. *Example: rows mounted at opening went from 100 to 13.*
- **Every row redrawn at every keystroke.** Stable callbacks and items, memoized rows, derived calculations not repeated. Count redraws in a test. *Example: 100 to 0.*
- **Hidden screens that redraw.** Screens kept alive under the current one react to every global change. Follow focus as an event and not as state, and do not notify a store when nothing visible changed. Freezing hidden screens can break navigation and forms: test it.
- **Heavy rows.** Create animations, listeners and gesture layers when needed, and share one listener for the whole app.
- **Animation of layout properties, or work on the main thread at the same moment.** Animate transform and opacity on the native or compositor thread.
- **Automatic memoization compilers** are a hypothesis like any other: measure on a release build and run the full UI tests before keeping them.

### Waiting decided by a clock

Often the longest delay the user feels, and invisible to profilers because nothing is working. For every "processing" state and every notification, add up timers, batch windows and polling intervals.

- **Work that waits for the next tick.** Wake the worker by event and keep the timer as a safety net. *Example: 24 to 48 s became less than 0.1 s.*
- **Multi-step job that returns to the queue at each step.** Wake the next step at once.
- **Queue that drains slowly.** Compute the time to empty it: items divided by items per minute. Then let each completed job start the next one, within explicit limits per user and in total. *Example: 200 items, longest wait from 37 to 8 minutes.* Traps: a failed job must not start another, or an outage becomes a loop; prove that nothing is lost or processed twice; respect the provider's limits.
- **Batch window applied to single events.** Grouping suits a burst of similar events, not an invitation. Which events are immediate is the user's choice.

### Load and capacity

- Increase concurrent users in steps, with think time between actions. Record median, 95th percentile, errors, processor, memory and **restarts** at each step. A database that ran out of memory and restarted can still show good times.
- The load generator must have headroom, or you measure the generator.
- Name what gives way first. Connection count can stay flat while the processor is full.
- Fix the expensive reads before buying a larger server, then measure again. *Example: 95th percentile with 50 people went from 2 s to 0.25 s on the same machine.*
- Say that the result belongs to that machine, and mark any conversion to "daily users" as an estimate.

## 4. Rank and write the findings

Rank by effect on the user, multiplied by how often it happens and how fast it grows, against effort and risk. State whether each problem hurts **today** or only **at a given size**: both are valid, but the user must know which one they are paying for.

For each finding:

```
### <ID> — <what the user suffers, in one line>
- Where: <layer, file:line>
- What happens today: <mechanism> [measured | read in the code]
- Evidence: <numbers, conditions, script>
- Effect: today <…>; at <size> <…>
- Fix: <the smallest one that removes the cause>
- Rejected alternatives: <and why>
- Expected gain: <number> [measured | hypothesis, how to measure]
- Risks, and how to verify
```

End with two lists: **what is already good and must not be touched**, and **what could not be measured**, with exact steps to do it. Check framework claims in the documentation of the installed version, not from memory.

## 5. Fix

- Fix the cause, not the symptom. A spinner, a longer cache or a larger server hides a bad query until the data grows.
- Take the cheap measurement first when it decides whether a larger piece of work is needed.
- Make one kind of change at a time, so that each gain has an owner. Split work by area and agree on shared files before working in parallel.
- Write the test first where a count can express it: requests to reach N rows, rows redrawn per keystroke, calls per page, modules reachable at startup. Check that it fails on the old code. Avoid tests on elapsed time: they fail on a busy machine.
- Keep compatibility: installed clients with the new backend, new clients with the old one. Know the deploy order and how to go back.
- Do not take a risk for a small gain. Leaving a 70 ms function alone because it decides who owes what to whom is a good decision: record it.

## 6. Verify

1. Run the **same** script, data and conditions as the baseline.
2. Compare outputs before and after: identical rows and totals, for more than one user, including edge cases and people who must *not* see something. Compare only when the data has stopped changing.
3. Run the project's tests, with the database on if queries changed.
4. Try the traps noted for that pattern, on a device if the interface changed.
5. Reread the diff, corrections included, looking for stale data, lost updates, duplicates and wider permissions.
6. If the number did not move, say so. Keep the change only if it has another measured benefit; otherwise revert it. Then look for the real cause.

## 7. Report

Lead with the outcome in plain words, then a table:

| What | Before | After | Measured where |
|---|---|---|---|

Then list, separately: done, done in part (and what is left), not done (and why), got worse or did not improve, and still to check on a real device or in production. Never present a local or emulator number as the user's real experience.
