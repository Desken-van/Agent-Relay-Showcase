# Agent Relay

Agent Relay is a Windows desktop workspace for coordinating software development with Codex and Claude Code. The developer can follow a task from the original request to implementation, review and a final decision. The workspace keeps the current step, handoff context and review outcome together across sessions.

[Workspace](#workspace) · [Walkthrough](#walkthrough-restore-keyboard-focus) · [Handoffs](#what-a-handoff-needs) · [Interrupted work](#interrupted-work-and-repeat-reviews)

## Workspace

![Illustrated Agent Relay workspace showing a sample coding task and its review stages](demo.png)

*Portfolio illustration with a fictional accessibility task. The layout shows where a developer checks the current step and the review before moving forward.*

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

![Illustrated handoff board with plan accepted, implementation revised, review resolved and developer decision pending](walkthrough.png)

*Illustrated state of the same fictional task near the end of review. The decision is still with the developer.*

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

This public showcase contains the project overview and two illustrated views of a sample workflow. Application source and development history are private.
