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

## Risk review

The team asked an AI assistant for the eight biggest risks for a four-to-five student team building each idea in one semester. We reviewed every item and added any risks the AI missed.

### Idea 1 - CertiForge

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
| :--- | :--- | :--- |
| **TOP 3 - AI can generate incorrect flashcards or quiz answers.** | Agree | Wrong technical facts could make students study the wrong information. We need source checks and a way for users to report errors. |
| **TOP 3 - RA 10173 privacy and account security failures.** | Agree | CertiForge will use accounts and study data. A breach or unclear consent could expose personal data and violate privacy duties. |
| **TOP 3 - The semester schedule is too short for AI, accounts, study modes, and deployment.** | Agree | The feature list is broad. A late integration problem could leave no working MVP before the deadline. |
| AI API costs or outages could stop flashcard generation. | Agree | A paid API may have usage limits or become unavailable. The team should plan a local fallback or a simple manual entry path. |
| PDF and document parsing may fail on varied file layouts. | Agree | PDFs can contain tables, images, or unusual formatting. Parsing errors could make generated cards incomplete or inaccurate. |
| The team may have uneven skills in AI, frontend, backend, and deployment. | Agree | A small team may depend on one person for a difficult feature. Pair work and shared setup notes can reduce this bottleneck. |
| Uploaded study documents may have copyright or licensing limits. | Agree | Students may upload paid or proprietary material. The app needs clear upload rules and should not redistribute user content. |
| The generated quiz flow may be slow or confusing for students. | Unsure | This depends on user testing. We will test with classmates before deciding whether the UX needs major changes. |
| Production deployment and monitoring may fail after a local demo works. | Agree | Environment variables, database migration, and hosting limits can break a release. We need staging checks and a rollback plan. |
| **AI missed - A user may enter personal or sensitive data into uploaded documents.** | Agree | This is more than account privacy. A study file may contain names, grades, or confidential work information. The app needs upload warnings and data minimization. |

#### CertiForge top 3 risks and reductions

| Top risk | One way to reduce it |
| :--- | :--- |
| Incorrect AI-generated facts | Require source text or citations for generated items, add confidence warnings, and let users flag or edit incorrect cards. |
| Privacy and account security failures | Collect only needed data, use consent and clear retention rules, encrypt data in transit and at rest, and restrict account access. |
| Schedule overload | Freeze a small MVP, deliver it by the first sprint review, and defer advanced quiz modes and extra integrations until the core works. |

### Idea 2 - PatchPilot

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
| :--- | :--- | :--- |
| **TOP 3 - Different operating systems and lab setups can make checks unreliable.** | Agree | Windows, Linux, package managers, and local versions can behave differently. A check that works on one machine may fail on another. |
| **TOP 3 - Automated fixes can damage files or lab settings.** | Agree | An incorrect remediation could delete data or break a student's environment. The tool should use dry-run, backup, and confirmation steps. |
| **TOP 3 - Testing across enough environments will exceed the semester schedule.** | Agree | A complete compatibility matrix is large. The team needs a narrow supported set and automated tests for common setups. |
| A checker can produce false positives or false negatives. | Agree | An incomplete rule may tell a student that a setup is healthy when it is not, or report an error that does not exist. Each rule needs known-good and known-bad tests. |
| Running with elevated privileges can expose security risks. | Agree | A command with administrator or root access could be abused or misconfigured. The tool should request only the permissions each check needs. |
| Team members may not know all supported platforms and package managers. | Agree | Knowledge gaps can create hidden assumptions. Assign platform owners and document setup and test steps for each supported environment. |
| Local scans may expose usernames, hostnames, file paths, or lab configuration. | Agree | These values can identify a person or reveal a lab setup. The local MVP should not transmit or store them unless users give clear consent. |
| Packaging and dependency installation may fail on student machines. | Agree | Missing runtimes, blocked package installs, or version conflicts can prevent the checker from running. Provide a documented standalone build or a minimal dependency list. |
| **AI missed - A shared lab machine could be changed for another user's session.** | Agree | A student may run the tool on a shared machine. A broad fix could modify another user's files or settings without their knowledge. |

#### PatchPilot top 3 risks and reductions

| Top risk | One way to reduce it |
| :--- | :--- |
| Environment differences | Define a small supported OS and tool matrix, use containers or VMs for tests, and show clear unsupported-environment messages. |
| Unsafe automated fixes | Default to dry-run, back up affected files, limit permissions, and require confirmation before changing system settings. |
| Schedule overload from compatibility testing | Prioritize the most common lab setup, automate core checks, and move uncommon OS or package-manager support to a later release. |

### RA 10173 privacy check

- **CertiForge:** Yes, it will collect personal data. An account can contain a name, email address, password hash, and study activity. Uploaded documents may also contain personal or sensitive information. The team will apply RA 10173 duties by collecting only needed data, explaining the purpose, obtaining consent where required, limiting access, securing data, and defining retention and deletion rules.
- **PatchPilot:** The local CLI MVP is not expected to collect or transmit personal data. It may process a username, hostname, file path, or lab configuration while checking a machine, so those values must not be saved or sent by default. If the team adds accounts, a web dashboard, telemetry, or remote logs, that version will collect personal data and must receive a new RA 10173 privacy review before release.
