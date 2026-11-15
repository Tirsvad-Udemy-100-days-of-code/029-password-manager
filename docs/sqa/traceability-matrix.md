# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [SA-001], [PP-001], [MIL-006] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-13 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [b4c2611] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline milestone, the wiki row, the new review records, the review of the plan, the concern coverage and the domain education of the edited documents; reviewed in autonomous mode, not independent | [d120b25] |

---

## Purpose

Tracks backward/forward links between artifact instances so that the Business Case's
cross-artifact traceability success criterion is measurable. A row is added or
updated whenever an artifact instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | Business Case | en | education | - | [SA-001], [UCD-001], [MIL-006] | [RC-024] (Go, re-review of the whole document), [RC-001] |
| [SA-001] | Stakeholder Analysis | en | education | [BC-001] | [US-001], [UCD-001] | [RC-025] (Go, re-review of the whole document), [RC-002] |
| [UCD-001] | Use Case Diagram | en | it | [BC-001], [SA-001] | [US-001] | [RC-003] |
| [US-001] | User Story | en | it | [BC-001], [UCD-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] | [RC-004] |
| [PP-001] | Project Plan | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006] | [RC-026] (Go, review against QC-PP-001) |
| [MIL-001] | Milestone | en | it | [BC-001], [US-001] | [MIL-002] | [RC-005] |
| [MIL-002] | Milestone | en | it | [BC-001], [US-001], [MIL-001] | [MIL-003] | [RC-006] |
| [MIL-003] | Milestone | en | it | [BC-001], [US-001], [MIL-002] | [MIL-004] | [RC-007] |
| [MIL-004] | Milestone | en | it | [BC-001], [US-001], [MIL-003] | [MIL-005] | [RC-008] |
| [MIL-005] | Milestone | en | it | [BC-001], [US-001], [MIL-004] | [MIL-006] | [RC-022] (revision 3; earlier [RC-017], [RC-009]) |
| [MIL-006] | Milestone | en | education | [BC-001], [PP-001], [MIL-005] | - | [RC-027] (Go) |
| [ADR-0001] | Architecture Decision Record | - | - | [BC-001], [SA-001] | [MIL-001], [MIL-003] | [RC-010] |
| MIL-001 Python (src, tests) | Python Source Code | - | - | [MIL-001], [ADR-0001] | - | [RC-011] |
| MIL-001 YAML (ci.yml, .yamllint.yml) | YAML File | - | - | [MIL-001] | - | [RC-012] |
| MIL-001 CI workflow (ci.yml) | CI Workflow | - | - | [MIL-001] | - | [RC-021] (supersedes [RC-020], [RC-019], [RC-018], [RC-013]) |
| MIL-002 Python (generator, tests) | Python Source Code | - | - | [MIL-002] | - | [RC-014] |
| MIL-003 Python (ui, tests) | Python Source Code | - | - | [MIL-003], [ADR-0001] | - | [RC-015] |
| MIL-004 Python (storage, ui save, tests) | Python Source Code | - | - | [MIL-004] | - | [RC-016] |
| MIL-005 publish-wiki workflow (publish-wiki.yml) | CI Workflow | - | - | [MIL-005] | - | [RC-023] (Go-with-conditions) |
| Wiki (`docs/wiki/`) | Wiki | en, da, ms | education | [BC-001], [MIL-006] | - | [RC-028] (Go-with-conditions) |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | [MIL-002], [MIL-003], [MIL-004] | - | - | Covered |
| CN-002 | [MIL-001], [MIL-006] | - | - | Covered |
| CN-003 | [MIL-002], [MIL-004] | - | - | Covered |
| CN-004 | [MIL-005] | - | - | Covered |
| CN-005 | [MIL-005] | - | - | Covered |
| CN-006 | [MIL-001] | [ADR-0001] | - | Covered |
| CN-007 | [MIL-006] | - | - | Covered |

## Coverage Notes

- No instance exists yet for DM, SSD, OC, SD, DCD, ERD, UC, DICT, KPI, BMC, BPMN or RA: the project is small and the Project Plan needs none of them.
- `-` in Upstream means foundational; in Downstream, nothing is built on it yet.
- RC-001 to RC-028 are autonomous stand-in reviews, not independent.
- The domain `education` applies to the documents edited in [MIL-006] (BC-001, SA-001, PP-001, MIL-006). US-001, UCD-001 and MIL-001 to MIL-005 keep the domain `it`: they are not edited in [MIL-006] and are not re-reviewed; the registry lists both domains. The earlier review records state the domain as it was at the time.
- [PP-001] is reviewed against `QC-PP-001`, which the framework added after the plan was written ([RC-026]).
- The source code and the workflow are reviewed in the records RC-011 to RC-023 and not again in [MIL-006], which changes no source file. The publish-wiki workflow of MIL-005 (RC-023) was removed from the repository on 2026-11-09 (pull request 37), because the git host now publishes `docs/wiki/` by a scoped workflow; its review record stays as history.
- The review records and this matrix have no QC checklist for themselves and are not reviewed.

---

[BC-001]: ../business-case.md
[MIL-001]: ../milestones/mil-001-baseline-and-tooling.md
[MIL-002]: ../milestones/mil-002-password-generator-logic.md
[MIL-003]: ../milestones/mil-003-tkinter-user-interface.md
[MIL-004]: ../milestones/mil-004-save-and-validate.md
[MIL-005]: ../milestones/mil-005-documentation-and-publishing.md
[PP-001]: ../project-plan.md
[RC-001]: ./reviews/rc-001-business-case.md
[RC-002]: ./reviews/rc-002-stakeholder-analysis.md
[RC-003]: ./reviews/rc-003-use-case-diagram.md
[RC-004]: ./reviews/rc-004-user-stories.md
[RC-005]: ./reviews/rc-005-mil-001.md
[RC-006]: ./reviews/rc-006-mil-002.md
[RC-007]: ./reviews/rc-007-mil-003.md
[RC-008]: ./reviews/rc-008-mil-004.md
[RC-009]: ./reviews/rc-009-mil-005.md
[SA-001]: ../stakeholder-analysis.md
[UCD-001]: ../use-case-diagram.md
[US-001]: ../user-stories.md
[b4c2611]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/b4c26115f240097da76782a8e84a5367198226b5
[ADR-0001]: ../adr/adr-0001-clipboard-without-pyperclip.md
[RC-010]: ./reviews/rc-010-adr-0001.md
[RC-011]: ./reviews/rc-011-mil-001-python.md
[RC-012]: ./reviews/rc-012-mil-001-yaml.md
[RC-013]: ./reviews/rc-013-mil-001-workflow.md
[RC-014]: ./reviews/rc-014-mil-002-python.md
[RC-015]: ./reviews/rc-015-mil-003-python.md
[RC-016]: ./reviews/rc-016-mil-004-python.md
[RC-017]: ./reviews/rc-017-mil-005-rev2.md
[RC-018]: ./reviews/rc-018-ci-workflow-rereview.md
[RC-019]: ./reviews/rc-019-ci-workflow-pinned.md
[RC-020]: ./reviews/rc-020-ci-workflow-actionlint.md
[RC-021]: ./reviews/rc-021-ci-workflow-actionlint-in-ci.md
[RC-022]: ./reviews/rc-022-mil-005-rev3.md
[RC-023]: ./reviews/rc-023-publish-wiki-workflow.md
[MIL-006]: ../milestones/mil-006-framework-baseline.md
[RC-024]: ./reviews/rc-024-business-case-baseline.md
[RC-025]: ./reviews/rc-025-stakeholder-analysis-baseline.md
[RC-026]: ./reviews/rc-026-project-plan-baseline.md
[RC-027]: ./reviews/rc-027-milestone-006.md
[RC-028]: ./reviews/rc-028-wiki.md
[d120b25]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/d120b25a3c12d62969f53666899f123ed177974d
