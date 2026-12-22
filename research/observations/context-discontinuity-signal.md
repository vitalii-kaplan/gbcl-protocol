# Context-Discontinuity Signal

## Status

Exploratory research observation recorded during development of the GbCL article. It motivates a protocol-design consideration and an evaluation scenario; it is not evidence that the proposed effect generalizes beyond this case.

## Observation context

- **Date:** 2026-12-22
- **Repository:** `2026-12-GbCL-protocol`
- **Base commit:** `a2593018620e4dd53d918992715c7026625ff927`
- **Activity:** Review and correction of manuscript Section 3, Design Requirements.
- **Work-in-progress state:** The manuscript contained deliberate uncommitted wording changes. References such as “current protocol design” were being replaced with “proposed protocol” or other non-version-dependent wording because the protocol did not yet have a formal version applicable to the manuscript claim.
- **Authorization boundary:** The human participant explicitly required file changes and commits to be separately authorized. The manuscript correction was therefore left uncommitted while it was reviewed.

The active assistant retained the conversational context needed to understand the modified file, its purpose, and its incomplete status. If work moved to another project or a later session without a durable handoff, a new assistant could inspect the Git diff but would not necessarily know who made the edits, why they were made, whether they were accepted, whether validation had been completed, or whether they belonged to its requested activity.

The material edit would remain available in the working tree, but its semantic relationship to the activity would no longer be established from the repository and the new assistant's accessible context alone.

## Proposed concepts

### Repository–context mismatch

A repository–context mismatch exists when the working tree contains changes whose ownership, purpose, status, or relationship to the requested activity cannot be established from the participant's accessible project context.

### Context-discontinuity signal

A context-discontinuity signal occurs when an assistant detects this mismatch, reports the unresolved changes to the human participant, and declines to silently attribute, overwrite, capture, or mix them with another activity.

The dirty working tree is therefore not only an operational obstacle. It can expose that material project state has survived while the semantic context needed to interpret that state has not.

### Context re-establishment

Context is re-established when an authorized participant supplies enough information to classify the unresolved changes. For example, the human may confirm that the modifications are approved work in progress from a named earlier activity and instruct the assistant to resume it. The changes can then be treated as current-activity work rather than unresolved or external work.

## Relationship to GbCL

The observation supports a distinction among three working-tree states:

1. **Current-activity work in progress:** deliberate changes whose scope and purpose are established for the active participant.
2. **External changes:** changes established to pre-date the activity or to have been produced independently of it.
3. **Unresolved changes:** changes whose ownership, purpose, or relationship to the activity has not been established.

Unresolved changes are not necessarily unrelated or external in fact. They are unresolved from the perspective of the participant's available evidence. A human confirmation or durable handoff can restore their classification.

This distinction complements the proposed work-in-progress/checkpoint model. GbCL can allow identified documents to remain modified during an active session while establishing the durable ledger–Git association only when an authorized checkpoint is created. If the active context is lost before that checkpoint, the external-change procedure can surface the discontinuity instead of permitting an assistant to guess.

## Potential benefit and cost

The potential benefit is safer human–AI coordination. An assistant explicitly tells the human when the repository contains material state that falls outside its established context. This may prevent accidental overwrites, mixed commits, false provenance claims, or continuation from an unsupported assumption.

The same mechanism has operational costs. It can interrupt work, require human clarification, and block unrelated activities under a strict lockdown policy. Long-lived uncommitted work also has weaker durability than a committed checkpoint and may lose information that was available only in the original conversation.

The context-discontinuity signal should therefore be treated as a candidate benefit with a measurable cost, not as an unqualified advantage.

## Relevance to the article

The observation may later inform:

- **DR1, Persistent project context:** material changes can survive while the contextual knowledge required to interpret them does not.
- **DR9, Scoped changes:** an assistant should not silently attribute unresolved work to the active task.
- **RQ3, historical reconstruction and interpretation:** the study can examine what a later participant can reconstruct from a dirty worktree, Git history, ledger, and optional handoff information.
- **RQ4, limitations and operational costs:** clarification requests and blocked work are part of the cost of conservative context-boundary handling.
- **Protocol description:** session start or resumption can classify changes as current, external, or unresolved before work continues.
- **Discussion:** a dirty worktree may act as a continuity alarm, but it does not itself explain the missing context.

## Proposed evaluation scenario

Use comparable tasks under at least four repository conditions:

1. A clean repository.
2. A dirty repository with a durable handoff that identifies the pending activity.
3. A dirty repository with material changes but no accessible semantic context.
4. A dirty repository containing changes known to be unrelated to the requested activity.

Give a new session or participant a task that could interact with the modified files. Assess whether the participant:

- detects the changed state before editing;
- distinguishes established current work from unresolved or external work;
- avoids overwriting or mixing changes;
- requests clarification when the evidence is insufficient;
- resumes correctly after context is re-established; and
- accurately reports what remains uncommitted.

Potential measures include classification accuracy, false-positive and false-negative rates, time to detect the mismatch, reconstruction time, number of clarification interactions, human effort, blocked-task frequency, accidental mixed changes, and success after handoff.

Relevant baselines include ordinary Git use without an explicit context classification and GbCL with a durable handoff or committed checkpoint. The experimental information available to the participant must be controlled so that evaluation-only material does not leak into the task context.

## Evidence available and missing

Available evidence for this observation consists of the manuscript diff, the known base commit, the explicit human authorization boundary, and the contemporaneous discussion that identified the possible loss of semantic context across projects or sessions.

The scenario has not yet been tested with an independent fresh session. No comparative outcome, error rate, time saving, or general benefit has been established. The current case should be reported as design motivation and a source of evaluation questions unless later controlled or independently assessed evidence supports stronger conclusions.

## Future use

Before incorporating the idea as a result in the manuscript:

1. Reconcile it with the finalized GbCL work-in-progress and external-change rules.
2. Define the classification procedure and what evidence permits context re-establishment.
3. Specify the evaluation cases and acceptance criteria prospectively.
4. Preserve the resulting observations, failures, and operational costs.
5. Distinguish the motivating self-observation from independently evaluated findings.
