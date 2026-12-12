# Project Process & Sprint Schedule

# Our Process

## Choosing a process
| Question | Idea 1 (CertiForge) | Idea 2 (PatchPilot) |
| :--- | :--- | :--- |
| Are requirements fixed and well understood? | No — study workflows and AI quiz formats will evolve with student feedback | Partially — lab environment checks are clear, but edge cases vary by setup |
| Could a failure harm people or break the law? | No physical harm, though user study data/accounts must follow RA 10173 | Low risk — misconfigured checks could disrupt a student's local lab setup |
| Will requirements change as users try it? | Yes — students will request different flashcard formats and exam modes | Yes — new lab dependencies and OS quirks will surface during testing |
| Can users give us feedback often? | Yes — BSCS/BSIT classmates at UPHSD Molino can test weekly builds | Yes — classmates and lab instructors can test pre-release builds each sprint |
| Will it run as a live online service? | Yes — hosted web app with AI flashcard generation and user accounts | Mostly local/CLI or web dashboard checker used before lab sessions |

## Our decision
We will use: Scrum with DevOps habits, with 2-week sprints.

Why it fits our project: Both CertiForge and PatchPilot serve student users whose needs will change once they try early versions, making short 2-week sprints and frequent classmate feedback a strong fit. Because CertiForge runs as a live online service handling student accounts and study data, we will add extra DevOps checks—automated tests, pull request reviews, and RA 10173 data privacy checks—before merging any release.

## Sprint Schedule

| Sprint | Start Date | End Date | Duration | Goal |
| :--- | :--- | :--- | :--- | :--- |
| **Sprint 0** | December 12, 2026 | January 10, 2027 | 4 weeks (setup) | Project selection, working agreement, process definition, user interview planning, and interview execution |
| **Sprint 1** | January 11, 2027 | January 24, 2027 | 2 weeks | Core CertiForge MVP (flashcard creation and study session mode) |
| **Sprint 2** | January 25, 2027 | February 7, 2027 | 2 weeks | AI flashcard generator, practice quiz mode, and progress tracking |
| **Sprint 3** | February 8, 2027 | February 21, 2027 | 2 weeks | Testing, bug fixes, UI polish, and final deployment |
