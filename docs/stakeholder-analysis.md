# Stakeholder Analysis

## Metadata
| Key | Value |
| --- | --- |
| ID | SA-001 |
| CrossReference | [BC-001], [MIL-006] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-13 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version | [b4c2611] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added concern IDs CN-001 to CN-006 (QC-SA-001 criterion 9), the baseline concern CN-007, the baseline milestone in the communication table and a conflict about the stand-in reviewer; set the domain to education; reviewed in autonomous mode, not independent | [d120b25] |

---

## Purpose

This analysis names the people who care about the MyPass project, how much power
and interest each has, and what they need from it. It uses the Power/Interest
grid and maps each concern to a FURPS+ (Functionality, Usability, Reliability, Performance, Supportability, plus constraints) attribute.

## Stakeholder Summary Table

| ID | Name | Role/Title | Organization | Power Level | Interest Level | Quadrant | Primary Concern (Business Language) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01 | Jens Tirsvad Nielsen | Course participant: Product Owner, developer and reviewer | Tirsvad | HIGH | HIGH | Manage Closely | Finish the Day 29 assignment with work worth sharing |
| S02 | Udemy coursists | Fellow course participants | Udemy 100 Days of Code | LOW | HIGH | Keep Informed | Readable, runnable code with the assignment's function names, and README instructions to run it |
| S03 | GitHub viewers | Visitors browsing for ideas | Public | LOW | LOW | Monitor | A clear repository description, topics and README, and no runtime dependencies |

## Power/Interest Classification Rationale

- **Manage Closely (S01):** decides scope, accepts the plan, and reviews every
  artifact; nothing proceeds without them.
- **Keep Informed (S02):** cannot change the project but are its main readers; they
  need accurate README and wiki content.
- **Monitor (S03):** casual visitors; they are served by a good first impression
  (description, topics, README) and need no direct communication.

## Primary Concerns and FURPS+ Mapping

| Concern ID | Stakeholder | Concern | FURPS+ attribute |
| --- | --- | --- | --- |
| CN-001 | S01 | Assignment is complete and passes its own tests | Functionality |
| CN-002 | S01 | Work follows the planning-first process | Supportability |
| CN-003 | S02 | Assignment function names (`generate_password`, `save`) are used | Functionality |
| CN-004 | S02 | Code is readable and runs after following the README | Usability |
| CN-005 | S03 | Repository explains itself in seconds | Usability |
| CN-006 | S03 | No runtime dependencies to install | Supportability |
| CN-007 | S01 | The project follows the common baseline of the framework, with the wiki in the framework's shape | Supportability |

## Communication Requirements

| ID | Channel | Frequency | Deliverable | Phase / Milestone |
| --- | --- | --- | --- | --- |
| S01 | Chat and pull request review | Per milestone | Accepted plan, review records, run summary | All |
| S02 | README and wiki (en, da, ms) | Once per release | Run and test instructions, screenshots | Documentation milestone |
| S03 | Repository description, topics, README | Once | Repository metadata | Documentation milestone |
| S01 | Pull request on the git host and end-of-run summary in chat | Once, for the baseline milestone | Documents, wiki and review records to read, and the stand-in decisions | [MIL-006] |

## Conflicting Interests and Mitigations

| Conflict | Stakeholders | Mitigation |
| --- | --- | --- |
| The lecture uses `pyperclip`, but viewers want no runtime dependencies | S02, S03 | Use Tkinter's clipboard; record the decision in an Architecture Decision Record (ADR) |
| Assignment structure is one script, but the course asks for `src/` and `tests/` | S02, S01 | Keep the assignment's function names and split user interface (UI) from logic in modules |
| The documents of the baseline milestone are accepted by an AI stand-in for S01, so that review is not independent | S01 | S01 authorised the stand-in for the baseline milestone only; every review record says `Mode: autonomous, not independent`, and the end-of-run summary lists each stand-in decision so that S01 can challenge it |

## Traceability Analysis

### Business Goal Alignment

| Stakeholder | Concern | Business Case objective |
| --- | --- | --- |
| S01 | Complete, tested assignment (CN-001, CN-002) | Objectives 1 to 5 of [BC-001] |
| S02 | Runnable, readable code with documentation (CN-003, CN-004) | Objectives 2, 4 and 5 of [BC-001] |
| S03 | Repository description, topics and README (CN-005, CN-006) | Objective 5 of [BC-001] |
| S01 | The project follows the common baseline of the framework (CN-007) | Objective 6 of [BC-001] |

## Sign-Off

Pending the review of S01 (stand-in review in autonomous mode). The changes of the baseline milestone were reviewed by the AI stand-in for S01 in the review record of this document (Go), autonomous, not independent; the sign-off stays pending until S01 confirms.

---

[BC-001]: ./business-case.md
[b4c2611]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/b4c26115f240097da76782a8e84a5367198226b5
[MIL-006]: ./milestones/mil-006-framework-baseline.md
[d120b25]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/d120b25a3c12d62969f53666899f123ed177974d
