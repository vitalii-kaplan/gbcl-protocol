# Instructions for AI Participants

## Project purpose

This repository is the canonical source of Git-backed Change Ledger (GbCL) and the workspace for a detailed research article describing the protocol, its use, intended benefits, evaluation, and limitations.

The repository applies GbCL to its own development. Treat that self-application as prospective evidence of feasibility, not as proof of comparative effectiveness.

## Read before working

At the start of a task, read the files relevant to the requested work. For any file-changing task, always read:

1. `AGENTS.md`.
2. `GbCL.md`.
3. The complete `history-log.json`.
4. `git status`, including staged, unstaged, untracked, conflicted, and in-progress state.

Also read:

- `GbCL-External-Changes.md` when any external change is present or appears during the task;
- `ADOPTION.md` only for starter-kit or initialization work;
- `docs/GbCL_Article_1_Research_Plan.md` for research design, article structure, requirements, evaluation, or manuscript work; and
- `docs/GbCL_Research_Reading_Guide.md` for literature-review planning and the initial related-work map.

Do not assume that chat history is authoritative project memory. Preserve material project information in the appropriate tracked artifact.

## Source authority and scope

Use the following precedence within the repository, subject to the user's current instructions:

1. `GbCL.md` for the normative protocol.
2. `GbCL-External-Changes.md` for external-change handling when triggered.
3. `docs/GbCL_Article_1_Research_Plan.md` for this study's research scope and design.
4. `docs/GbCL_Research_Reading_Guide.md` as a curated starting guide, not a completed literature review.
5. `README.md` as a human-facing overview.

Keep the general GbCL protocol distinct from project-specific AI guidance. `AGENTS.md` is not a mandatory part of GbCL and must not be copied into adopting repositories as if it were protocol text.

Keep the GbCL protocol article distinct from broader proposed studies on scientific reproducibility and automated verification. Mention companion work only where it clarifies boundaries or future application; do not make this article depend on unevaluated later studies.

## Planned repository structure

This repository combines the authoritative GbCL protocol with the research project and Springer LNCS article about that protocol. Use the following structure as the project grows:

```text
.
├── docs/                       # Research plans and reading guidance
├── research/                   # Objectives, questions, methodology, evaluation plan, limitations
├── literature/
│   ├── literature-review.md   # Tracked synthesis
│   ├── references.bib         # Tracked bibliography
│   ├── notes/                 # Tracked source notes
│   └── papers/                # Ignored downloaded publications
├── specification/             # Research-specific requirements and conceptual model
├── evaluation/
│   ├── criteria.md
│   ├── procedures/
│   ├── cases/
│   ├── evidence/
│   └── results/
├── manuscript/
│   ├── main.tex               # Springer LNCS manuscript entry point
│   ├── sections/              # Section-level LaTeX sources
│   ├── figures/               # Tracked manuscript inputs
│   ├── tables/                # Tracked manuscript inputs
│   ├── latexmkrc              # Reproducible build configuration
│   ├── Makefile               # Documented build entry points
│   ├── vendor/                # Ignored local template files unless redistribution is permitted
│   └── build/                 # Ignored generated PDF and temporary LaTeX files
├── scripts/                    # Research, validation, and build-support scripts
├── tests/                      # Protocol and tooling tests
└── artifacts/                  # Deliberately preserved research artifacts, not routine build output
```

Do not create empty directories or placeholder `.gitkeep` files. Create a planned directory only when adding its first meaningful file. Directory names in `.gitignore` may exist before the corresponding directory is created.

Keep downloaded cited publications under `literature/papers/`; track bibliographic metadata, review text, and source notes instead of downloaded PDFs. Build the manuscript into `manuscript/build/` so generated PDFs and temporary LaTeX files remain untracked. Preserve a submission or archival PDF only through a later explicit project decision; routine article PDFs are build outputs.

Before committing Springer LNCS class, bibliography-style, or template files, verify that their redistribution terms permit it. Otherwise keep local copies under the ignored `manuscript/vendor/` directory and record the required template source and version in tracked documentation.

## Required GbCL workflow

For each completed file-changing activity:

1. Establish a clean and understood repository state before editing.
2. Under this project's `REPOSITORY_LOCKDOWN` policy, stop before changing files if any external change exists anywhere in the repository.
3. Define one coherent logical change and select a concise imperative message.
4. Generate one unused whole-seconds POSIX change UID.
5. Make only the scoped changes requested.
6. Validate the affected artifacts appropriately.
7. Append exactly one truthful record to `history-log.json`; never alter or delete prior records merely to correct them.
8. Record only materials actually reviewed and checks actually completed. State limitations, unknowns, failures, and unresolved issues explicitly.
9. Recheck repository status immediately before staging. If a new external change appears, stop and apply `GbCL-External-Changes.md`.
10. Stage only explicit related paths, including `history-log.json`.
11. Inspect the staged diff, staged path list, JSON validity, and whitespace errors.
12. Commit the ledger record and its described files together with the exact subject `[2026-12-GbCL-protocol][CHANGE_UID] MESSAGE`.
13. Inspect the resulting commit and report its hash, subject, actual path list, validation, limitations, and any remaining worktree changes.

Do not push, publish, create a release, submit a manuscript, send correspondence, or modify a remote without separate user authorization.

Read-only investigation does not require a commit unless it produces a durable project record. If a material finding is added only to the ledger, commit that ledger-only change under the same protocol.

## Research and writing rules

- Treat proposed benefits and expected contributions as hypotheses until supported by evaluation.
- Distinguish protocol conformance from correctness, completeness, authenticity, scientific validity, and proof that a reported check occurred.
- Distinguish Git's authoritative tracked diff from the ledger's explanatory assertions.
- Do not claim that GbCL invented Git-based provenance, structured logging, persistent project documentation, or research artifact packaging.
- Compare relevant existing approaches, including ordinary Git, independent activity logs, W3C PROV, DataLad, and RO-Crate, where supported by reviewed sources.
- Cite only sources checked for the specific claims they support. Separate full-text review from metadata or secondary descriptions.
- Define evaluation criteria before interpreting results. Do not change requirements silently to fit favourable evidence.
- Separate self-demonstration from independent evaluation and feasibility from superiority.
- Record unsuccessful results, protocol deviations, operational costs, privacy constraints, and threats to validity.
- Do not represent a model's private reasoning as captured provenance. Record observable inputs, actions, artifacts, decisions, and stated rationale at an appropriate level.
- Use precise, reader-facing prose. Clearly distinguish the normative protocol, the current reference implementation, proposed tooling, research plans, and demonstrated results.

## Manuscript prose style

- Write in a formal scientific style that remains clear and readable. The prose should be restrained but not dry, and accessible without becoming conversational or simplistic.
- Prefer direct sentences, familiar precise terms, and explicit logical connections. Avoid ornate or fashionable wording, unnecessary jargon, promotional language, rhetorical exaggeration, and telegraphic fragments.
- Use technical terms consistently and define unfamiliar concepts when they first become necessary. Do not replace a precise established term merely for stylistic variety.
- Organize paragraphs by their role in the argument. For each design requirement, first formulate the question or problem, then explain why it matters, and finally state how it can be checked or measured and what that evidence cannot establish.
- Express this structure through connected article prose rather than editorial labels such as `Problem`, `Importance`, or `Assessment`, unless such labels are explicitly required for the manuscript format.
- Keep claims proportional to the evidence and separate intended properties, protocol conformance, empirical findings, and limitations.

## Editing boundaries

- Preserve the append-only history of `history-log.json`.
- Apply protocol changes prospectively and document their effective version or revision.
- Do not rewrite earlier commits or records merely to make them conform to later rules.
- Keep one logical activity within one commit whenever practical.
- Do not mix unrelated cleanup, formatting, generated outputs, or research changes into the active change.
- Preserve user work and unrelated changes. Never stash, reset, restore, clean, delete, overwrite, or capture external work unless the applicable protocol and explicit authorization allow it.
- Exclude secrets, credentials, sensitive personal identifiers, and unnecessary confidential information from ledger records and commit subjects.
- Do not commit downloaded literature, routine LaTeX build output, or locally supplied template files covered by `.gitignore`.

## Validation expectations

At minimum for documentation-only changes:

- parse `history-log.json` with a JSON parser;
- verify changed relative Markdown links resolve;
- run `git diff --check` before staging and on the staged diff;
- inspect the complete relevant diff for factual consistency and scope; and
- confirm the ledger UID and message exactly match the planned commit subject.

Use stronger checks when code, schemas, generated artifacts, datasets, or evaluation materials are introduced. Record the checks and their observed results without implying unperformed review.
