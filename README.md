# Git-backed Change Ledger (GbCL)

Git-backed Change Ledger (GbCL) is a lightweight protocol for connecting the explanation of a project change with the exact files changed in Git.

For every completed logical change, GbCL creates two complementary records:

1. A structured entry in `history-log.json` explains the purpose, reviewed material, material changes, findings, validation, and limitations.
2. A Git commit preserves the authoritative file-level change.

The ledger entry and commit share a change UID and short message. The stable project ID remains in ledger metadata. This makes the relationship understandable to people and processable by tools without storing a commit hash inside the commit that creates the record.

## Why GbCL

Long-running projects accumulate decisions, corrections, evidence, and unfinished questions across many work sessions. This is especially visible in human–AI collaboration, where a conversation is temporary but the project continues.

Git preserves committed content well, but an ordinary commit message may not explain what evidence was reviewed, which checks were performed, or what remains uncertain. A separate activity log can provide that context, but without an explicit link it may be difficult to determine which material change it describes.

GbCL joins these two representations:

| Git commit | GbCL ledger record |
|---|---|
| Exact tracked changes | Purpose and context |
| Parent and resulting project state | Material reviewed |
| Commit metadata | Findings and decisions |
| Recoverable file history | Validation and its reported outcome |
| Authoritative diff | Limitations and unresolved issues |

## Core convention

A GbCL commit subject has this form:

```text
MESSAGE [CHANGE_UID]
```

For example:

```text
Update evidence checklist [1735689600]
```

The corresponding ledger record contains the same UID and message:

```json
{
  "change_uid": "1735689600",
  "message": "Update evidence checklist",
  "activity": "Updated the evidence checklist after reviewing the current sources.",
  "reviewed": ["The materials actually examined"],
  "changes": ["The material changes made"],
  "key_findings": ["Findings that future work should retain"],
  "validation": ["Checks actually performed and their results"],
  "limitations": ["Outstanding checks and scope boundaries"]
}
```

The ledger update and the files it describes are committed together. Later corrections receive a new UID, record, and commit; prior records are not silently rewritten.

GbCL 1.3 uses this subject form and keeps the project ID in ledger metadata. Version 1.2 also put the message first but included the project ID; earlier versions put both identifiers first. Those historical commits remain valid and are not rewritten.

## What the protocol provides

GbCL is designed to support:

- traceability between a structured activity record and an actual Git change;
- persistent project context across human and AI work sessions;
- human-readable explanations alongside machine-readable records;
- explicit reporting of completed validation and known limitations;
- reconstruction and interpretation of earlier committed project states;
- separation of the current activity from unrelated or pre-existing work; and
- use across AI tools and providers without depending on a specific platform.

These are design objectives, not proof that every ledger statement is correct or that a changed artifact is valid. Git records committed tracked content, while the ledger contains explanatory assertions. Independent review and suitable evaluation remain necessary.

## Using GbCL

To adopt GbCL in another Git repository:

1. Read [`ADOPTION.md`](ADOPTION.md).
2. Copy the starter-kit files identified there.
3. Initialize the project ledger prospectively and record the exact GbCL revision used.
4. Select an external-change policy; the safe default is `REPOSITORY_LOCKDOWN`.
5. For each completed logical change, follow the workflow in [`GbCL.md`](GbCL.md).
6. Load [`GbCL-External-Changes.md`](GbCL-External-Changes.md) whenever unrelated, pre-existing, or concurrent changes are detected.

GbCL does not require an AI assistant. Humans, AI assistants, or mixed teams can maintain the same representation. Project-specific AI instructions such as `AGENTS.md` are useful in some repositories but are not part of the protocol itself.

## Repository contents

- [`GbCL.md`](GbCL.md) — authoritative core protocol.
- [`GbCL-External-Changes.md`](GbCL-External-Changes.md) — conditional policies for dirty or concurrently modified worktrees.
- [`ADOPTION.md`](ADOPTION.md) — starter-kit initialization procedure.
- [`history-log.json`](history-log.json) — this repository's own append-only GbCL ledger.
- [`docs/GbCL_Article_1_Research_Plan.md`](docs/GbCL_Article_1_Research_Plan.md) — primary plan for the GbCL research article and evaluation.
- [`docs/GbCL_Research_Reading_Guide.md`](docs/GbCL_Research_Reading_Guide.md) — initial methodology, related-work, and standards reading guide.
- [`AGENTS.md`](AGENTS.md) — project-specific instructions for AI participants.

## Research status

This repository also supports a planned design science research article about GbCL. The protocol exists and is being used prospectively in its own development. Its comparative benefits, operational costs, robustness, and general applicability remain research questions until evaluated with appropriate evidence.

Self-application demonstrates that the protocol can be used in this setting; it does not by itself establish superiority over ordinary Git or independently maintained activity logs. The research plan therefore proposes technical conformance checks, controlled comparisons, case evidence, and independent interpretability assessments.

## Scope and limitations

GbCL does not capture every command, private model computation, external service state, untracked artifact, or unsuccessful intermediate action. It does not prevent Git history from being rewritten, authenticate authorship by itself, or establish scientific or software correctness.

The protocol records observable project changes and declared evidence at the granularity of stable, reviewable checkpoints. Privacy, access restrictions, repository policy, and human authorization continue to apply.

## Origin and license

Git-backed Change Ledger (GbCL) was created by Vitalii Kaplan.

- Canonical source: https://github.com/vitalii-kaplan/git-backed-change-ledger
- Repository license: MIT; see [`LICENSE`](LICENSE).
- License for copied GbCL starter materials: MIT; see [`GbCL-LICENSE`](GbCL-LICENSE).
