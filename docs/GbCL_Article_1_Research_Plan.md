# Article 1 — Git-backed Change Ledger (GbCL)

## Research plan and proposed manuscript structure

**Working title:** Git-backed Change Ledger (GbCL): A Lightweight Protocol for Traceable AI-Assisted Development

**Research approach:** Design Science Research (DSR), supported by technical validation, controlled demonstrations, comparative evaluation, and case-study evidence.

**Status:** Proposed study and article outline. The protocol exists, but its research evaluation and scientific conclusions remain to be established.

**Authoritative protocol repository:** https://github.com/vitalii-kaplan/git-backed-change-ledger

**Companion study:** Towards Verifiable AI-Assisted Scientific Research: A Git-backed Change Ledger Approach.

**Companion reading guide:** `GbCL_Research_Reading_Guide.md`.

---

## 1. Research motivation

AI-assisted development often consists of numerous interactions, tasks, decisions, corrections, and validations distributed across sessions. The project's lifetime is substantially longer than any individual conversation with an AI assistant.

A durable project workspace can preserve the information necessary for future work: requirements, instructions, decisions, findings, methods, and current artifacts. The workspace can act as persistent project memory for both human participants and AI assistants.

However, preserving the current project state is not sufficient for understanding how it developed. A conventional Git repository preserves the exact committed changes to its tracked files, but ordinary commit messages may contain too little information about the purpose of a change, the evidence reviewed, validation performed, or remaining limitations. An independent activity log can contain this semantic information, but it may not be systematically associated with the actual file-level changes.

GbCL addresses this specific design problem by linking a structured, human- and machine-readable ledger to Git commits using a shared change identifier and message.

The central idea is:

> GbCL connects the semantic description of a project transformation with its material representation in version control.

The protocol is not limited to AI-generated code. It is a general change-management method particularly relevant to projects where humans and AI assistants collaborate over extended periods.

## 2. Research objectives and questions

The objective is to design, formalise, demonstrate, and evaluate a lightweight protocol that integrates persistent project memory with version-controlled change provenance.

- **RQ1:** How can structured development records be systematically linked to actual version-controlled changes?
- **RQ2:** Which properties of development history can be automatically validated under GbCL?
- **RQ3:** To what extent does GbCL support the reconstruction and interpretation of previous development activities?
- **RQ4:** What are the limitations and operational costs of adopting GbCL?

These questions distinguish the design of a useful artifact from scientific investigation of its properties. The article should answer them with explicit requirements and evaluation evidence, not only describe how to use the repository template.

## 3. Research methodology

Use Design Science Research as the organising research approach.

The artifact under investigation is the **GbCL protocol**. Its specification, starter kit, and any validation tools are research artifacts supporting the implementation and evaluation of that protocol.

Following the general approach described by Peffers et al. (2007), organise the research around:

1. Problem identification and motivation.
2. Definition of solution objectives and design requirements.
3. Design and development of the artifact.
4. Demonstration in relevant development contexts.
5. Evaluation against independently defined requirements.
6. Communication of the research and preservation of its artifacts.

Wieringa (2014) provides a more detailed software-engineering-oriented methodology. Venable et al. (2016) provide a framework for designing the evaluation of artifacts.

Design science does not require a large observational dataset, regression, or hypothesis testing. It does require systematic evidence, justified evaluation criteria, and conclusions that correspond to the strength of the evaluation.

## 4. Existing design of GbCL

The current design described in the protocol repository provides the starting point. The following summary reflects the version inspected during the previous discussion; the versioned specification is authoritative.

- A logical change is represented by one ledger record and one corresponding Git commit.
- The change UID and shared short message associate the record and commit within the project ledger identified by its stable project ID.
- The current convention uses whole POSIX seconds for the change UID, with checks against identifier reuse.
- Starting with GbCL 1.3, the commit subject has the format:

  `MESSAGE [CHANGE_UID]`

  Version 1.2 used `MESSAGE [PROJECT_ID][CHANGE_UID]`; version 1.1 and the implicit 1.0 baseline used `[PROJECT_ID][CHANGE_UID] MESSAGE`. Existing history retains the rule active when each checkpoint was created.

- The ledger is maintained as an append-only `history-log.json`.
- The ledger record preserves the activity, reviewed materials, changes, findings, validation actually performed, and limitations.
- The ledger update and related tracked files are committed together.
- Unrelated or pre-existing changes are handled through defined external-change policies.
- Corrections introduce new records rather than silently modifying earlier history.
- Sensitive data and unnecessary confidential identifiers are excluded from records and commit subjects.
- A starter kit supports adoption in other repositories.
- Project-specific `AGENTS.md` instructions are not mandatory parts of the GbCL protocol.
- Existing project-specific descriptive fields may be retained.

This approach differentiates the protocol from a platform-specific AI memory system. The AI assistant is a participant in the process rather than a necessary component of the technical representation.

### 4.1. Complementary representations

| Git commit | GbCL ledger |
|---|---|
| Exact committed file states and changes | Purpose and context of the activity |
| Parent and resulting revision | Materials reviewed |
| Tracked content differences | Material findings and decisions |
| Commit metadata | Validation performed and its reported outcome |
| Historical reconstruction | Limitations and unresolved issues |

Git provides evidence of recorded changes, not proof of their correctness or completeness. The ledger provides explanatory assertions, which must not be confused with independent proof of the events reported.

## 5. Design requirements

Requirements should be specified and justified before the evaluation. They may be revised through a documented design process, but should not be silently changed to fit favourable results.

| ID | Design requirement | Intended property |
|---|---|---|
| DR1 | Persistent project context | Relevant recorded knowledge survives the end of a conversation. |
| DR2 | Change identification | Recorded activities are distinguishable within the applicable project and history scope. |
| DR3 | Artifact traceability | A ledger record can be associated with the corresponding actual Git change. |
| DR4 | Historical reconstruction | Previous committed project states can be recovered. |
| DR5 | Machine readability | Records and links can be processed automatically. |
| DR6 | Human readability | Explanations remain understandable to future maintainers. |
| DR7 | Append-only recording | Later corrections do not silently replace prior records. |
| DR8 | Platform independence | The protocol does not require a particular AI model or provider. |
| DR9 | Scoped changes | Unrelated modifications are not silently attributed to one activity. |
| DR10 | Low adoption cost | Adoption does not require disproportionate new infrastructure or effort. |
| DR11 | Explicit validation | Completed checks, their results, and known limitations are recorded. |

Distinguish mandatory protocol invariants from desirable qualities such as interpretability and low overhead. The latter require empirical evaluation rather than a purely syntactic check.

## 6. Conceptual and formal model

Let:

- $S_i$ denote a committed project state.
- $C_i$ denote a logical development activity.
- $L_i$ denote its ledger record.
- $G_i$ denote its corresponding Git commit.
- $p_i$ denote the project identifier.
- $u_i$ denote the change UID.
- $m_i$ denote the shared message.

In a simple linear history, a recorded activity transforms the prior project state into a resulting state:

$$
S_{i-1} \xrightarrow{C_i} S_i.
$$

The activity has two linked representations: the semantic ledger record $L_i$ and the version-controlled change $G_i$.

Within a project ledger, define the association key as:

$$
k=(u_i,m_i).
$$

The stable project ID $p_i$ identifies the applicable ledger and project context. The UID and message are matched to the commit subject.

Define a correspondence predicate:

$$
J(L_i,G_i)=
\begin{cases}
1,& k(L_i)=k(G_i),\\
0,& \text{otherwise}.
\end{cases}
$$

Key equality is necessary for the basic association, but not a complete definition of protocol conformance.

Additional predicates can establish whether:

- Exactly one new record was appended by the corresponding logical commit.
- The previous ledger records remain unchanged within the evaluated parent–child history.
- The new record is part of the same commit as the associated file changes.
- The commit subject conforms to the prescribed format.
- The UID is unique within its declared scope.
- Required fields and policy-dependent constraints are present.

The complete retained history may be represented as a directed acyclic graph rather than a linear sequence. Branches, merges, rebases, and cherry-picks therefore require explicit interpretation.

The formalisation should establish what is machine-checkable. It must not be presented as a proof that an activity was correctly performed or that every relevant event was recorded.

## 7. Proposed manuscript structure

The suggested proportions are planning aids, not journal requirements.

| Section | Suggested proportion | Purpose |
|---|---:|---|
| 1. Introduction | 10% | Motivation, research problem, questions, contributions |
| 2. Background and Related Work | 15% | Existing approaches, definitions, research gap |
| 3. Design Requirements | 10% | Justification and operationalisation of desired properties |
| 4. The GbCL Protocol | 25% | Conceptual model, normative rules, workflow |
| 5. Reference Implementation | 10% | Template, adoption, verification tooling |
| 6. Evaluation | 20% | Evaluation methodology, observations, results |
| 7. Discussion and Limitations | 8% | Interpretation, trade-offs, threats to validity |
| 8. Conclusion | 2% | Supported contributions and further work |

### 7.1. Introduction

Establish the persistent-memory and change-traceability problems. Explain why neither ordinary Git nor an independent narrative log necessarily captures the association of semantic context with material file changes.

Introduce GbCL after explaining the problem. State the research questions and intended contributions.

### 7.2. Background and Related Work

Cover:

1. Version control and software change management.
2. Software provenance and development traceability.
3. Persistent memory and context management in AI-assisted development.
4. Structured activity logging.
5. Existing provenance standards and research artifact management.
6. Repository-level instructions and human–AI collaboration.

Compare with W3C PROV, DataLad, RO-Crate, and conventional version-control approaches where relevant. These mechanisms already address important parts of the broader provenance problem. Do not claim that GbCL invents Git-based provenance or structured logging.

The literature review should establish which requirements remain insufficiently addressed by existing approaches and explain the intended scope of GbCL.

### 7.3. Design Requirements

Explain the origin of each design requirement, its intended benefit, and the criteria for evaluating it.

Consider requirements from relevant literature, practical development needs, and the constraints of ordinary repositories. Explain trade-offs between completeness, adoption overhead, privacy, interoperability, and human readability.

### 7.4. The GbCL Protocol

Recommended subsections:

- Conceptual model and terminology.
- Project identifiers and change identifiers.
- Ledger structure and extension fields.
- Commit-message convention.
- Development activity lifecycle.
- Atomicity and scope of logical changes.
- Handling pre-existing and external changes.
- Validation and review records.
- History integrity and correction procedures.
- Initialisation and prospective adoption.
- Privacy, safety, and publication boundaries.
- Applicability to other version-control systems, where relevant.

Include formal definitions for verifiable invariants and clearly distinguish the protocol from implementation-specific choices.

### 7.5. Reference Implementation

Describe the existing protocol repository and starter kit. Explain the relationship between the authoritative protocol, conditional external-change guidance, starter files, and project-local configuration.

Potential additional research artifacts:

- A machine-readable definition of required ledger fields, with explicit extension rules.
- A validator that associates commit subjects with ledger updates.
- A history-inspection utility.
- Conformance test fixtures.
- An adoption procedure and documentation.

These are proposed extensions, not capabilities assumed to be implemented already. A lightweight textual protocol can remain usable without additional tooling.

### 7.6. Evaluation

Report both the evaluation design and results. Define the baselines, cases, units of analysis, criteria, instrumentation, and assessment procedure before presenting outcomes.

If required by a target journal, split this into a separate research-methods section and results section.

### 7.7. Discussion and limitations

Interpret which requirements were satisfied, which were not, and under what conditions. Discuss usability, compatibility, adoption effort, and limits of the evidence.

### 7.8. Conclusion

Summarise demonstrated findings rather than restating hoped-for benefits. Identify the relationship to the second study without anticipating its results.

## 8. Evaluation plan

### 8.1. Baselines

Compare the proposed method against relevant alternatives:

1. Conventional Git history with normal commit messages.
2. Git history supplemented by an independent activity log.
3. GbCL, integrating structured activity records with corresponding Git commits.

The comparison should be fair: baseline approaches should be implemented competently, and shared project documentation should be held constant where the objective is to isolate the value of ledger–commit linkage.

A separate evaluation can examine the effect of persistent-memory organisation on cross-session continuity if that is an explicit objective of the article.

### 8.2. Evaluation procedures

| Property | Procedure |
|---|---|
| Identifier uniqueness | Search for duplicate identifiers in the declared scope. |
| Ledger–commit association | Match records to commit metadata and inspect ambiguity. |
| Append-only behaviour | Compare ledger states across evaluated parent–child commits. |
| Historical reconstruction | Recover selected historical repository states. |
| Change scope | Inspect actual Git diffs and compare them with the recorded activity. |
| Validation traceability | Inspect whether reported checks have supporting evidence. |
| Human interpretability | Ask independent participants to recover the purpose and outcomes of recorded changes. |
| Portability | Apply the protocol in different project or AI environments. |
| Cross-session continuity | Evaluate whether a new session can obtain relevant context from persisted information. |
| Adoption and maintenance costs | Record time, effort, storage, and administrative overhead. |
| Robustness | Examine failed tasks, unrelated changes, concurrent activities, incomplete records, and policy violations. |

### 8.3. Evidence collection

Use controlled conformance tests, systematically documented demonstrations, and real project histories.

Possible evaluation data include ledger records, commits, diffs, test outcomes, task-level timing, reconstruction outcomes, and independent review assessments.

Define the unit of analysis: a logical activity, an associated commit, a project, or an evaluation task. Do not treat repeated observations from one project as automatically independent.

Use descriptive statistics and qualitative analysis where appropriate. Advanced statistical methods are not obligatory. If comparative effectiveness claims are made, the design must support them.

### 8.4. Evaluation interpretation

Demonstrating that the repository can follow its own protocol establishes feasibility. It does not establish superiority over other methods.

Tests of syntactic and structural invariants establish conformance, not the accuracy of semantic records or correctness of project artifacts.

Independent review, controlled comparisons, and additional projects will strengthen the evidence.

## 9. Limitations and open design questions

The article should explicitly address:

- Git records only committed tracked material, not all development actions.
- Ordinary Git history can be rewritten; file hashes alone do not establish authenticity or completeness.
- The ledger contains assertions that can be inaccurate or incomplete.
- A recorded validation result is not an independent attestation that the check occurred.
- Whole-second POSIX identifiers may collide in concurrent or distributed work. Sequential checks do not resolve cross-branch collisions automatically.
- Stable project identifiers remain local ledger metadata; cross-repository interoperability may require a more explicit namespace.
- Branches, merges, rebases, and cherry-picks require a defined scope for interpreting repeated UIDs and associated commits.
- The one-change–one-commit rule does not capture every intermediate action or unsuccessful attempt.
- Flexible domain-specific fields improve adoption but may weaken machine interoperability.
- Information held by external tools or inaccessible services may not be preserved.
- Additional recording work may impose substantial overhead in some environments.
- Privacy requirements can constrain what may be recorded or published.
- Agent-generated records need review; they should not be treated as guaranteed accurate.

These limitations should guide the design and evaluation instead of being hidden. A protocol suited to individual researchers and small teams can be valuable without being universally appropriate for large distributed teams.

## 10. Research repository organisation

Create a separate repository for the first study. Adopt GbCL from the beginning using the current starter kit, recording the exact upstream revision or release. Preserve authoritative specification changes in the protocol repository rather than creating independent divergent specifications.

Suggested study-specific organisation, in addition to the adopted GbCL files:

```text
gbcl-study/
├── README.md
├── AGENTS.md
├── history-log.json
├── research/
│   ├── OBJECTIVES.md
│   ├── RESEARCH_QUESTIONS.md
│   ├── METHODOLOGY.md
│   ├── EVALUATION_PLAN.md
│   └── LIMITATIONS.md
├── literature/
│   ├── literature-review.md
│   └── references.bib
├── specification/
│   ├── requirements.md
│   └── conceptual-model.md
├── evaluation/
│   ├── criteria.md
│   ├── procedures/
│   ├── cases/
│   ├── evidence/
│   └── results/
├── scripts/
├── tests/
├── manuscript/
└── artifacts/
```

The study specification directory should contain research-specific formalisation, requirements, and design analysis, with references to the authoritative GbCL protocol version.

Define evaluation criteria before the main evaluation. Record changes to the protocol and study design prospectively, including reasons for revisions and known limitations of earlier versions.

## 11. Intended contributions and deliverables

1. A conceptual model connecting persistent project memory with version-controlled change history.
2. The GbCL protocol and defined conformance properties.
3. A reusable reference template and adoption procedure.
4. Evaluation evidence concerning feasibility, traceability, interpretability, robustness, and cost.
5. A precise description of the properties GbCL can and cannot establish.
6. Publication-specific archived research artifacts, including the applicable protocol version and evaluation evidence.

The article should be submitted as a design science research article, methodology paper, or technical research paper with appropriate evaluation. A publication category called *Study Protocol* generally means a plan for future research, rather than an article about a developed change-management protocol.

## 12. Relationship to Article 2

Article 1 evaluates GbCL as a general-purpose development and traceability method. Article 2 investigates its application to scientific research provenance and independent verification.

The first study should use GbCL prospectively so that its real development history provides research material for the second. This self-application is useful evidence of feasibility, but independent cases and evaluations are still needed.

Do not duplicate the first article's protocol contribution in the second paper. The second should cite the established specification and focus on research-specific evidence, verification, reproducibility, and their limits.

All research objectives and expected benefits in this document remain proposals until supported by evaluation. The final terminology, article title, and venue should be selected in light of related work and study results.
