# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006], [US-001] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-10-13 | Deprecated | Jens Tirsvad Nielsen | S01 | Initial version | [b4c2611] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-006, its schedule row, scope coverage, dependency, risks and Gantt entries, the No-Go rule and a closed issue; gave the planning assumptions their source; brought the open issues about the wiki publication and the CI runner up to date; recorded which documents keep the domain it; set the domain to education; reviewed in autonomous mode, not independent | [d120b25] |

---

## Purpose

Schedule the five gateways that deliver the MyPass password manager within the
one-week window of [BC-001], from the repository baseline to publication. A sixth gateway, [MIL-006], added on 2026-11-16, brings the finished project to the baseline of the framework.

## Planning Assumptions

- Week 1 starts 2026-10-13 and the plan of the first five gateways ends by 2026-10-19: one week (source: [BC-001], Constraints).
- One gateway per one to two days (decision of S01); S01 owns and approves every gateway (source: [SA-001]).
- Autonomous mode: reviews are stand-in reviews by the AI and are recorded as such (source: [BC-001], Constraints).
- Each gateway is one branch and one pull request that closes its issues (decision of S01).
- The baseline gateway [MIL-006] starts 2026-11-16 and ends by 2026-11-23, one week (source: [BC-001], Assumptions). It is the only gateway outside the window of the first five, because of the agreed minimum quality baseline of the framework.
- For [MIL-006] S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints; [SA-001], Conflicting Interests and Mitigations).
- The domain of the documents edited in [MIL-006] (BC-001, SA-001, PP-001, MIL-006, TM-001) is education. US-001, UCD-001 and MIL-001 to MIL-005 are not edited in [MIL-006] and keep the domain `it`, which the registry still lists; they are not re-reviewed (source: S01's instruction for the baseline of the course projects).

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline and tooling | [MIL-001] | 2026-10-13 to 2026-10-14 | 2026-10-14 | S01 | none (technical) | pyproject, layout, Doxyfile, CI, ADR | [Milestone 1][Milestone-1] |
| Password generator logic | [MIL-002] | 2026-10-14 to 2026-10-15 | 2026-10-15 | S01 | US-001.02 | `generate_password` and tests | [Milestone 2][Milestone-2] |
| Tkinter user interface | [MIL-003] | 2026-10-15 to 2026-10-16 | 2026-10-16 | S01 | US-001.01, .02, .03, .06 | runnable window with generation and clipboard | [Milestone 3][Milestone-3] |
| Save and validate | [MIL-004] | 2026-10-16 to 2026-10-17 | 2026-10-17 | S01 | US-001.04, .05, .06 | validated, confirmed saving to `data.txt` | [Milestone 4][Milestone-4] |
| Documentation and publishing | [MIL-005] | 2026-10-17 to 2026-10-19 | 2026-10-19 | S01 | US-001.07 | README, screenshots, 3-language wiki, repo metadata | [Milestone 5][Milestone-5] |
| Framework baseline | [MIL-006] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical) | The framework release, the wiki in the framework's shape, the README in the framework template, the licence metadata, the traceability matrix and the review records | [Milestone 6][Milestone-6] |

```plantuml
@startgantt
Project starts 2026-10-13
[Baseline and tooling] starts 2026-10-13 and ends 2026-10-14
[Password generator logic] starts 2026-10-14 and ends 2026-10-15
[Tkinter user interface] starts 2026-10-15 and ends 2026-10-16
[Save and validate] starts 2026-10-16 and ends 2026-10-17
[Documentation and publishing] starts 2026-10-17 and ends 2026-10-19
[Framework baseline] starts 2026-11-16 and ends 2026-11-23
[MIL-001 Go/No-Go] happens 2026-10-14
[MIL-002 Go/No-Go] happens 2026-10-15
[MIL-003 Go/No-Go] happens 2026-10-16
[MIL-004 Go/No-Go] happens 2026-10-17
[MIL-005 Go/No-Go] happens 2026-10-19
[MIL-006 Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| MyPass application with the assignment's function names | [MIL-002], [MIL-003], [MIL-004] |
| Automated tests | [MIL-001], [MIL-002], [MIL-004] |
| pyproject.toml, constants.py, .gitignore, `.venv` instructions, Doxyfile | [MIL-001], [MIL-005] |
| README and three-language wiki with screenshots | [MIL-005] |
| Repository description and topics | [MIL-005] |
| The baseline: framework release, wiki shape, README template, licence metadata, traceability matrix, review records | MIL-006 |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005 → MIL-006
```

A No-Go on a gateway moves every later date by the rework time; there is no slack
beyond the end date of 2026-10-19. A No-Go on [MIL-006] leaves the program and the earlier gateways as they are; S01 decides the new date.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The Gitea wiki cannot be written through the API | Wiki not published | Wiki is a git repository (`<repo>.wiki.git`); push to it over SSH, and keep a copy in `docs/wiki/` |
| No display for screenshots in CI or on the machine | Missing screenshots | Capture on the development machine with the app running |
| Gitea token lacks permission to edit repository settings | Description and topics not set | Stop and report; S01 sets them in the web UI |
| A check required on the pull request of [MIL-006] fails | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 7 of [BC-001]) |
| The documents of [MIL-006] are reviewed by an AI stand-in for S01 | A defect is missed because the review is not independent | Every review record says `Mode: autonomous, not independent`; the end-of-run summary lists each stand-in decision (trace: the stand-in risk of [BC-001]) |

## Open Issues

- "Python greater than 3.13" is read as `>=3.13`; confirm if 3.14 or newer is meant.
- Wiki naming (closed in [MIL-006]): the wiki pages were in `wiki/` and the translations were named `Page.da`; the baseline moved the pages to `docs/wiki/`, renamed the translations to the framework's file names (`Page-da`, `Page-ms`), gave every page the language line in the framework's form, a sidebar in the framework's shape and a Project Documents page. The host publishes `docs/wiki/` by a scoped workflow of the host after a merge; the pages `Page.da` and `Page.ms` that the earlier publishing created stay on the host until S01 removes them.
- The workflow `ci.yml` runs on a runner with the label `mypass-ci`. When 2026-11-16 was checked on the git host, its runs on `main` and on the pull requests were cancelled before any step ran, because no runner with that label was online; the shared workflows Validate, Release and OpenGrep ran and passed. The checks required on the pull request of [MIL-006] are these shared workflows; S01 decides whether to bring the `mypass-ci` runner online or to change `runs-on` (see the workflow header and the condition of [RC-013]).

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[US-001]: ./user-stories.md
[MIL-001]: ./milestones/mil-001-baseline-and-tooling.md
[MIL-002]: ./milestones/mil-002-password-generator-logic.md
[MIL-003]: ./milestones/mil-003-tkinter-user-interface.md
[MIL-004]: ./milestones/mil-004-save-and-validate.md
[MIL-005]: ./milestones/mil-005-documentation-and-publishing.md
[b4c2611]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/b4c26115f240097da76782a8e84a5367198226b5
[Milestone-1]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/147
[Milestone-2]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/148
[Milestone-3]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/149
[Milestone-4]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/150
[Milestone-5]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/151
[MIL-006]: ./milestones/mil-006-framework-baseline.md
[RC-013]: ./sqa/reviews/rc-013-mil-001-workflow.md
[Milestone-6]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/milestone/541
[d120b25]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/029-password-manager/commit/d120b25a3c12d62969f53666899f123ed177974d
