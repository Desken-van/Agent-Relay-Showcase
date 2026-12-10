# Agent Relay

Agent Relay is a desktop workspace for coordinating software development across coding agents. The developer can assign implementation and review to Codex, Claude Code or a configured local model, then follow the task from the original request to the final decision. The workspace keeps the current step, handoff context and review outcome together across sessions.

[Desktop screenshots](#desktop-screenshots) · [Badge Engine 3way benchmark](#badge-engine-3way-benchmark) · [Workspace](#workspace) · [Walkthrough](#walkthrough-restore-keyboard-focus) · [Handoffs](#what-a-handoff-needs) · [Interrupted work](#interrupted-work-and-repeat-reviews)

## Desktop screenshots

The full-window captures show the installed Agent Relay desktop build on Linux. The project and keyboard-focus task were created in an isolated demo workspace.

### Run workspace

The Run view shows the draft task, provider roles, planning and review stages, and the next action. Codex is assigned to planning and review, and Claude is assigned to implementation. The task is waiting for its specification.

[![Agent Relay Run workspace with a draft keyboard-focus task and its workflow stages](screenshots/agent-relay-run-wayland.png)](screenshots/agent-relay-run-wayland.png)

### Task setup

The task form shows the request, reviewer and implementer selection, and maximum review rounds for the sample project.

[![Agent Relay task form filled with an example accessibility change](screenshots/agent-relay-task-setup-wayland.png)](screenshots/agent-relay-task-setup-wayland.png)

## Badge Engine 3way benchmark

The three-way benchmark compared **Codex + Claude**, **Claude + Claude** and **Claude + local Strata** on software implementation and review. The order below is **reviewer + implementer**. Results are from completed development runs summarized on December 2, 2026. The benchmark recorded elapsed time, hidden acceptance checks, mutation-test results and provider usage.

### Same task, three completed runs

Each configuration ran the same Node.js log-processing task against a 461-file fixture. The same 28 hidden cases and 40 source mutations were used to evaluate the resulting code. This is one completed run per configuration.

| Reviewer + implementer | Elapsed | Hidden cases | Mutations detected | Claude cost | Claude input / cached / output | Codex input / cached / output |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Codex + Claude** | 27.8 min | 27/28 | 36/40 | $2.45 | 3.497M / 3.112M / 66k | 2.432M / 1.769M / 42k |
| **Claude + Claude** | 8.7 min | 27/28 | 35/40 | $2.18 | 2.292M / 1.954M / 61k | — |
| **Claude + Strata** | 56.1 min | 27/28 | 35/40 | $1.98 | 1.274M / 0.972M / 65k | — |

Input counts include cached tokens. The dollar column is measured **Claude usage**. Codex cost was unmeasured. Strata used a local RTX 3060, and hardware and electricity were outside the cost figures. A dash indicates an unavailable or inapplicable measurement.

### Smaller tasks across repeat runs

A broader set covered the log-processing fixture and a counting task. The two tasks had 28 and 40 hidden cases, respectively. Time and cost columns summarize completed runs. Hidden and mutation test results use the completed runs for which that result was recorded.

| Reviewer + implementer | Runs completed / attempted | Median elapsed | Median recorded hidden pass rate | Median mutations detected | Median Claude cost |
| --- | ---: | ---: | ---: | ---: | ---: |
| Codex + Claude | 7/9 | 29.5 min | 100% | 36/40 | $2.69 |
| Claude + Claude | 12/13 | 8.3 min | 100% | 36/40 | $2.21 |
| Claude + Strata | 15/18 | 63.9 min | 100% | 35/40 | $2.29 |

The project and harness changed during this series. The completion counts describe these trials. An attempt could stop at a workflow or environment limit, so the percentages do not isolate model reliability.

### Application task and token speed

The three configurations also ran a Whisper/Vulkan integration task in DEUS. It exercised a longer change with several implementation and review cycles.

| Reviewer + implementer | Completed / attempted | Recorded wall time on completed runs | Measured Claude cost on completed runs |
| --- | ---: | ---: | ---: |
| Codex + Claude | 1/3 | 5.8 h | $37.07 |
| Claude + Claude | 3/3 | 5.3 and 7.2 h, one duration unavailable | $25.84–$26.50 |
| Claude + Strata | 3/5 | 3.0–5.1 h | $1.51–$6.19 |

Elapsed time includes pauses and waits. The dollar figures include only the Claude calls captured by the run accounting. They are partial costs for the task.

A **separate local runtime test** on October 9, 2026 measured Strata's output generation. The median was **12 output tokens/s** with RAM under pressure, **33 tokens/s** with RAM available and **34 tokens/s** with RAM available and the prompt cache enabled. Median time per turn in those three conditions was **25.2 s**, **10.2 s** and **9.0 s**. Claude and Codex usage counters in the three-way comparison give token totals. Their model-only generation rates were unavailable.

The result is a record of observed trade-offs. On the shared fixture, all three configurations passed 27 of 28 hidden cases. The recorded runtime ranged from 8.7 to 56.1 minutes. The repeat trials, local measurements and longer integration task each illuminate a different part of that range.

## Workspace

A coding session can produce working changes while leaving several questions open. Which part of the request did the assistant implement? Which checks ran against the change currently under review? Is there a finding that still needs a decision? Agent Relay gives those questions a place in the task record, so a long conversation is one source of evidence instead of the only way to understand progress.

| Area | What it records | What the developer can decide |
| --- | --- | --- |
| Task | Objective, scope and acceptance conditions | Whether the requested change is precise enough to begin |
| Plan | Proposed steps and checks | Whether to narrow the change or authorise implementation |
| Implementation | Summary, affected behaviour and verification results | Whether the candidate is ready for review |
| Review | Findings, their disposition and current outcome | Whether to send a finding back or accept the change |
| Handoff | The next action and evidence it depends on | Whether another session has enough context to continue |

## Walkthrough: restore keyboard focus

The example starts with a small desktop accessibility issue. A developer opens Settings from the keyboard, dismisses the dialog and cannot tell where focus landed. The goal is to return focus to the triggering control and preserve existing dismissal behaviour. That gives both implementation and review a concrete success condition.

1. **Define the scope.** Record the expected focus behaviour on ordinary dismissal. Identify which exit paths are part of the task and keep the broader Settings navigation outside the change.
2. **Review the plan.** The developer asks the implementation assistant to trace the opening and closing paths and proposes checks for keyboard dismissal and pointer dismissal. The plan can be adjusted before work starts.
3. **Implement and attach evidence.** The implementation summary explains when the focus target is restored and identifies the checks that ran. It also states what still needs an interactive check.
4. **Review independently.** The reviewer compares the candidate with the request and flags a case where the original trigger may no longer be available. The finding carries enough context for the implementer to revisit it.
5. **Return with a revised candidate.** The next handoff explains how the missing trigger is handled. The developer can inspect which evidence belongs to this iteration and whether the finding was addressed.
6. **Make the final decision.** Once the review and relevant checks are available, the developer chooses whether the current candidate is ready.

## What a handoff needs

A useful handoff tells the next participant where to start. It names the requirement that is being addressed, records what changed and makes unresolved questions visible. The next reviewer can use the summary to orient themselves, then inspect the candidate and supporting checks directly.

| Evidence | Example from the walkthrough |
| --- | --- |
| Acceptance condition | Closing the dialog returns focus to the control that opened it when that control still exists |
| Implementation note | The ordinary close path restores focus after dismissal |
| Check result | The keyboard dismissal check passed in the sample workflow |
| Review finding | The trigger may be unavailable after the view changes |
| Disposition | The revised candidate handles an unavailable trigger, with that path called out for recheck |
| Next decision | Developer verifies the revised behaviour and approves or returns the candidate |

A review can contain a mix of findings and observations. An item that changes the acceptance decision needs an explicit disposition. A note for a future task can stay documented without keeping the current task open indefinitely. Recording that choice makes it possible to reconstruct why a candidate moved forward.

## Interrupted work and repeat reviews

If a session ends mid-task, the task record provides a restart point. The next action depends on where work stopped. An interrupted implementation needs its last verified state. An interrupted review needs the candidate, prior findings and the checks still outstanding. An open approval needs a person to make a decision with the evidence in view.

| If work stops here | Resume from | Question to resolve |
| --- | --- | --- |
| Before implementation | Accepted scope and plan | Is the plan still the task the developer wants? |
| Mid-implementation | Latest summary and completed checks | Which paths still need implementation or verification? |
| With a finding open | The finding and its affected behaviour | What change or evidence would resolve it? |
| After a revision | Revised candidate and previous review | Which checks or findings need re-evaluation? |
| At approval | The current review and remaining limits | Is the evidence sufficient for the developer to proceed? |

A review applies to the candidate that was inspected. A later revision can change the assumptions behind an earlier check. The review notes help the developer decide what needs another look, especially when a fix affects more than the behaviour covered by the original finding.

## Portfolio scope

This public showcase contains the benchmark results, project overview and a sample workflow. Application source and development history are private.
