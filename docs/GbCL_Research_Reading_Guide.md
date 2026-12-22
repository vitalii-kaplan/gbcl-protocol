# Reading Guide — GbCL, Design Science Research, and Scientific Reproducibility

## Purpose

This guide collects the publications and standards recommended in the preceding discussion about the two proposed GbCL studies.

It serves two purposes:

1. Learn how to conduct and report methodological, technical, and case-study research rather than relying exclusively on statistical research designs.
2. Establish the related work necessary to position GbCL in the fields of software change provenance, research artifact preservation, and reproducibility.

The bibliographic details and DOI links below are drawn from the sources identified in the previous discussion. This is a curated starting reading list, not a completed or exhaustive literature review. The publications were identified for topical and methodological relevance, not ranked by a current citation count.

## 1. Recommended reading order

| Priority | Publication | Main purpose | Relevant study |
|---|---|---|---|
| 1 | Wieringa (2014), Design Science Methodology | Learn the overall research methodology for software engineering artifacts. | Both |
| 2 | Peffers et al. (2007), Design Science Research Methodology | Understand how a new methodology can be introduced, demonstrated, and evaluated. | Article 1 |
| 3 | Soiland-Reyes et al. (2022), Packaging research artefacts with RO-Crate | Study a specification- and methodology-oriented publication. | Both |
| 4 | Leo et al. (2024), Recording provenance of workflow runs with RO-Crate | Study an application and extension of a general provenance approach. | Article 2 |
| 5 | Venable et al. (2016), FEDS | Design a defensible evaluation of the proposed artifact. | Both |
| 6 | Runeson & Höst (2009), Case study research in software engineering | Plan and report real-world case-study assessments. | Especially Article 2 |
| 7 | Halchenko et al. (2021), DataLad | Understand closely related Git-based provenance and research-data management. | Both |
| 8 | Sandve et al. (2013), Ten Simple Rules | Understand established principles of computational reproducibility. | Article 2 |

The first four are particularly relevant for learning how to organise the research and its articles. FEDS and Runeson and Höst should be read before the main evaluation is designed and conducted.

---

## 2. Research methodology

### 2.1. Roel J. Wieringa — Design Science Methodology for Information Systems and Software Engineering

**Reference**

Wieringa, R. J. (2014). *Design Science Methodology for Information Systems and Software Engineering*. Springer.

- DOI: [10.1007/978-3-662-43839-8](https://doi.org/10.1007/978-3-662-43839-8)
- Type: Methodology textbook.

**Why read it**

This is the most important book recommendation for the proposed research programme. It explains how to develop and investigate designed artifacts in software engineering and information systems.

Pay attention to the relationship between practical problems, design objectives, knowledge questions, validation, and empirical evaluation.

**Application to GbCL**

- Separate the practical problem of incomplete development provenance from the research question concerning the proposed solution.
- Define an artifact and its intended properties.
- Establish validation and evaluation criteria.
- Distinguish feasibility from general effectiveness.
- Explain trade-offs, boundaries, and threats to validity.

### 2.2. Peffers et al. — A Design Science Research Methodology for Information Systems Research

**Reference**

Peffers, K., Tuunanen, T., Rothenberger, M. A., & Chatterjee, S. (2007). A design science research methodology for information systems research. *Journal of Management Information Systems, 24*(3), 45–77.

- DOI: [10.2753/MIS0742-1222240302](https://doi.org/10.2753/MIS0742-1222240302)
- Type: Peer-reviewed journal article.

**Why read it**

The article establishes an approach to design science research through problem identification, solution objectives, artifact design, demonstration, evaluation, and communication. The paper itself introduces and evaluates a methodology.

**Application to GbCL**

Use this as a methodological foundation for Article 1 and as a structural example of how a scientific publication can make a methodological contribution without primarily reporting relationships in observational data.

Study how the authors motivate the artifact, define its objectives, connect its development to related research, and present evidence supporting its utility.

### 2.3. Runeson and Höst — Guidelines for conducting and reporting case study research in software engineering

**Reference**

Runeson, P., & Höst, M. (2009). Guidelines for conducting and reporting case study research in software engineering. *Empirical Software Engineering, 14*(2), 131–164.

- DOI: [10.1007/s10664-008-9102-8](https://doi.org/10.1007/s10664-008-9102-8)
- Type: Peer-reviewed journal article.

**Why read it**

Provides guidance tailored to software engineering case-study research, including planning, conducting, evaluating, and reporting such work.

**Application to GbCL**

Use it to establish case boundaries, selection criteria, units of analysis, evidence collection, validity considerations, and reporting procedures.

It is especially relevant to Article 2, where the first research project and additional projects can be assessed using preserved histories.

It is also relevant to future knime2py research.

### 2.4. Venable, Pries-Heje, and Baskerville — FEDS

**Reference**

Venable, J., Pries-Heje, J., & Baskerville, R. (2016). FEDS: A framework for evaluation in design science research. *European Journal of Information Systems, 25*(1), 77–89.

- DOI: [10.1057/ejis.2014.36](https://doi.org/10.1057/ejis.2014.36)
- Type: Peer-reviewed research article.
- Publisher page: [Springer](https://link.springer.com/article/10.1057/ejis.2014.36)

**Why read it**

FEDS is specifically concerned with planning and conducting evaluations of artifacts developed through design science research.

**Application to GbCL**

Use it to develop both articles' evaluation strategies:

- Identify evaluation objectives.
- Decide which properties require technical checks and which require practical assessment.
- Select suitable evaluation settings.
- Distinguish formative evaluation used to improve the artifact from evaluation used to assess the resulting design.
- Establish what conclusions the evidence can support.

Do not postpone this reading until after collecting evaluation results.

---

## 3. Publications to use as structural examples and related work

### 3.1. Soiland-Reyes et al. — Packaging research artefacts with RO-Crate

**Reference**

Soiland-Reyes, S., Sefton, P., Crosas, M., Castro, L. J., Coppens, F., Fernández, J. M., Grüning, B., La Rosa, M., Leo, S., Ó Carragáin, E., Portier, M., Trisovic, A., RO-Crate Community, Groth, P., & Goble, C. (2022). Packaging research artefacts with RO-Crate. *Data Science, 5*(2), 97–138.

- DOI: [10.3233/DS-210053](https://doi.org/10.3233/DS-210053)
- Archived manuscript and supporting material: [Zenodo](https://zenodo.org/records/5833456)
- Preprint: [arXiv:2108.06503](https://arxiv.org/abs/2108.06503)
- Type: Peer-reviewed journal article.

**Why read it**

RO-Crate presents a structured approach to packaging research artifacts together with metadata in a machine-readable form.

This is a particularly useful structural example for Article 1 because its contribution centres on design, representation, specification, implementation, and applicability.

**What to examine**

- How the problem is defined before the proposed specification.
- How the authors justify their design principles.
- How they relate the method to existing standards.
- How they present the specification and its practical implementations.
- How they support applicability and discuss boundaries.

**Application to GbCL**

GbCL should be distinguished from research artifact packaging, while possible compatibility should be investigated. RO-Crate may provide a mechanism for archiving research outputs together with relevant GbCL provenance records.

### 3.2. Leo et al. — Recording provenance of workflow runs with RO-Crate

**Reference**

Leo, S., Crusoe, M. R., Rodríguez-Navas, L., Sirvent, R., Kanitz, A., De Geest, P., Wittner, R., Pireddu, L., Garijo, D., Fernández, J. M., Colonnelli, I., Gallo, M., Ohta, T., Suetake, H., Capella-Gutierrez, S., de Wit, R., Kinoshita, B. P., & Soiland-Reyes, S. (2024). Recording provenance of workflow runs with RO-Crate. *PLOS ONE, 19*(9), e0309210.

- DOI: [10.1371/journal.pone.0309210](https://doi.org/10.1371/journal.pone.0309210)
- [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC11386446/)
- Preprint: [arXiv:2312.07852](https://arxiv.org/abs/2312.07852)
- Type: Peer-reviewed journal article.

**Why read it**

The authors present a workflow-execution provenance extension to RO-Crate, describe its implementation across workflow systems, and demonstrate its application.

This is a useful structural example for the relationship between the two planned papers:

- One paper establishes a general representation or method.
- Another investigates its use in a more specific provenance domain.

**Application to GbCL**

Consider how recorded development activity could relate to preserved computational workflow execution provenance. The two are not identical: a research change ledger records project evolution, whereas a workflow-run record describes a particular execution.

Investigate compatibility, complementary coverage, and the potential for a research-specific GbCL profile.

### 3.3. Halchenko et al. — DataLad

**Reference**

Halchenko, Y. O., et al. (2021). DataLad: Distributed system for joint management of code, data, and their relationship. *Journal of Open Source Software, 6*(63), 3262.

- DOI: [10.21105/joss.03262](https://doi.org/10.21105/joss.03262)
- [Publisher and full author list](https://joss.theoj.org/papers/10.21105/joss.03262)
- [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC11514317/)
- Type: Peer-reviewed research software article.

**Why read it**

DataLad is a Git-based system for managing code, data, and associated provenance. It is particularly relevant related work and should not be overlooked.

**Application to GbCL**

Compare:

- Usage of Git as a provenance mechanism.
- Management of artifacts and their relationships.
- Activity and transformation records.
- Support for reconstruction and reproducibility.
- Adoption requirements and implementation dependencies.
- Semantic context and AI-assisted development-specific requirements.

The aim is not to claim that GbCL is the first system using Git to preserve research provenance. Investigate precisely where the scope and operational conventions differ.

The citation above uses “et al.” for readability. Import the complete publication metadata from the publisher when preparing the final bibliography.

### 3.4. Sandve et al. — Ten Simple Rules for Reproducible Computational Research

**Reference**

Sandve, G. K., Nekrutenko, A., Taylor, J., & Hovig, E. (2013). Ten simple rules for reproducible computational research. *PLOS Computational Biology, 9*(10), e1003285.

- DOI: [10.1371/journal.pcbi.1003285](https://doi.org/10.1371/journal.pcbi.1003285)
- [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC3812051/)
- Type: Published guidance article.

**Why read it**

Provides established guidance for preserving computational research, including the importance of version control, documenting analysis procedures, and maintaining the information needed to reproduce results.

**Application to GbCL**

Use it as a foundation for Article 2. The proposed contribution is not the recommendation to use Git in research, but the investigation of whether a structured Git-backed change-management convention can strengthen the traceability and verification of AI-assisted research processes.

---

## 4. Existing standards and publication practices

These are standards and policy resources rather than ordinary peer-reviewed research articles. Cite them as such.

### 4.1. W3C PROV

- [PROV Overview](https://www.w3.org/TR/prov-overview/)
- [PROV Data Model](https://www.w3.org/TR/prov-dm/)
- [PROV Ontology](https://www.w3.org/TR/prov-o/)
- [PROV Model Primer](https://www.w3.org/TR/prov-primer/)

The PROV family defines conceptual models and representations for provenance involving entities, activities, agents, and their relationships.

Study whether GbCL records and Git states can be mapped to established provenance concepts. Be explicit about information that GbCL does not record.

### 4.2. RO-Crate

- [RO-Crate project and specification](https://www.researchobject.org/ro-crate/)
- Related published papers: Sections 3.1 and 3.2 above.

Research Object Crate provides a structured mechanism for packaging research artifacts and their associated metadata.

Investigate the feasibility of including a versioned GbCL history and verification report in research artifact packages.

### 4.3. ACM Artifact Review and Badging

- [ACM Artifact Review and Badging Policy](https://www.acm.org/publications/policies/artifact-review-and-badging-current)

The policy distinguishes artifact availability, artifact evaluation, and validation of research results. These are relevant institutional practices for the second study.

GbCL-based checks might complement existing assessment procedures by improving access to research process evidence. They cannot replace expert scientific peer review.

### 4.4. PLOS ONE publication categories

- [What We Publish](https://journals.plos.org/plosone/s/what-we-publish)
- [Criteria for Publication](https://journals.plos.org/plosone/s/criteria-for-publication)
- [Submission Guidelines](https://journals.plos.org/plosone/s/submission-guidelines)

These pages help distinguish methodological research articles from articles that publish plans for future research.

The fact that GbCL is a protocol does not mean the appropriate article category is necessarily *Study Protocol*. An evaluated development protocol is better presented as a research article describing a method, technical artifact, or design science contribution.

Check the target venue's current rules before submission.

---

## 5. Literature review organisation

### Article 1 — The GbCL protocol

Investigate the following research areas:

1. Design science research in software engineering.
2. Version control, configuration management, and software evolution.
3. Structured software change and activity logging.
4. Development and software provenance.
5. Repository-level persistent project memory and context management.
6. AI-assisted software development and long-running agents.
7. Traceability and attribution of changes.
8. Existing provenance standards and Git-based approaches.
9. Artifact validation, adoption, and operational overhead.

The review should establish what GbCL adds to existing approaches and which design requirements are already addressed elsewhere.

### Article 2 — Reproducibility of AI-assisted research

Investigate:

1. Computational reproducibility and replicability.
2. Scientific research process provenance.
3. Research artifact packaging and archiving.
4. Scientific workflows and execution provenance.
5. AI-assisted research reporting and transparency.
6. Research integrity and independent verification.
7. Scientific claim and evidence traceability.
8. Automated artifact assessment and evaluation.
9. Current publication and artifact-review practices.
10. Privacy, data access, and ethical implications of research activity logs.

The review should distinguish preserving evidence from independently verifying that evidence, reproducing computational results, and establishing scientific validity.

## 6. Reading and note-taking practices

For each publication, record:

- Complete citation and DOI or authoritative URL.
- Publication type and relationship to the proposed studies.
- Research problem and primary contribution.
- Research methodology and article structure.
- Artifact or conceptual model introduced.
- Demonstration and evaluation procedures.
- Evaluation criteria and evidence.
- Important limitations and threats to validity.
- Connections and differences relative to GbCL.
- Relevant claims with exact page or section references, where available.

Separate notes about the content of the research from notes about how the paper is organised. Both are valuable for these studies.

Preserve the literature review and bibliographic records within each research project's versioned workspace. Cite only sources that have been checked for the particular claims they support. Where a source cannot be accessed, clearly distinguish metadata or secondary descriptions from full-text examination.

## 7. Main recommendation

Start with Wieringa's textbook and Peffers et al. to understand the research methodology. Read the two RO-Crate articles as structural models of a general specification paper and a more application-oriented provenance paper.

Read FEDS and Runeson and Höst before establishing the evaluation plan. Use DataLad, Sandve et al., and the cited standards to identify existing solutions and avoid overstating novelty.

These sources form a starting foundation. A systematic or otherwise transparently described literature search should follow before either article makes claims about the novelty, general applicability, or superiority of GbCL.
