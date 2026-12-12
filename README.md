## Working Agreement

### Sprint 1 Roles
- **Product Owner:** Axeil Achia M. Escabal (@AxeilAchia-Escabal)
- **Scrum Master:** Hoby Ace Jericho Josol (@Milkfish1010)
- **Developers:** Aahron Garcia (@Garcia-Aahron), John Miko Sarsalijo (Copiem)


### Team Rules
| Question | Agreement |
| :--- | :--- |
| **Where do we talk?** | Messenger group chat for daily coordination and quick updates; GitHub Issues and Pull Requests for task tracking and code reviews. |
| **When do we meet?** | Async Daily Scrum check-in in Messenger every weekday by 9:00 PM, plus live sprint planning and review during our BSCS 3213L lab day. |
| **How fast do we reply?** | Within 12 to 24 hours on school days, and within 4 hours on sprint deadlines or lab days. |
| **How do we decide?** | Open team discussion followed by a majority vote; the Sprint 1 Product Owner breaks any ties on backlog priorities. |
| **What if someone can't finish a task?** | Notify the Scrum Master and team in Messenger at least 2 days before the sprint deadline so the task can be reassigned or split. |
| **What if someone stops contributing?** | The team reaches out privately first to check in; if there is no response or improvement, we escalate the issue to our lab instructor. |

## Definition of Done
- [ ] Meets all acceptance criteria written in the GitHub issue
- [ ] Reviewed and approved by at least one other team member via Pull Request
- [ ] All automated tests and build checks pass with zero errors
- [ ] No API keys, passwords, tokens, or personal user data are exposed in the repository
- [ ] README.md or relevant project documentation is updated if features or setup steps changed
- [ ] Any AI assistance used during the task is logged in AI_LOG.md

## Team Reflection

### 1. Which Agile value from the Manifesto will be hardest for your team, and why?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** Responding to change over following a plan will likely be the hardest value for me because we have fixed class deadlines and other third-year CS coursework alongside this project. When user interviews reveal new feature requests for CertiForge, it will take discipline to reprioritize our backlog instead of sticking rigidly to our initial plan or overloading a sprint.
- **Aahron Garcia (@Garcia-Aahron):** Customer collaboration over contract negotiation will be the hardest value for our team. It is tempting to just build straight from our initial feature list and course rubric instead of regularly testing early builds with busy BSCS/BSIT classmates and IT exam takers. Getting honest feedback on our study modes every two weeks will take real effort when everyone is juggling exams and deadlines.
- **Hoby Ace Jericho Josol (@Milkfish1010):** Individuals and interactions over processes and tools will be hardest for me as Product Owner. A board or checklist cannot replace a direct conversation about a confused user. I will keep the backlog visible, ask each teammate for a short status, and resolve unclear priorities before they become delays.
- **John Miko Sarsalijo:** Working software over comprehensive documentation will be the hardest balance for me as a developer. Between lab checkpoints, process docs, and two-week sprints alongside other subjects, it is easy to spend too much time polishing docs instead of getting a working build out early for classmates to test.

### 2. Which risk did the AI get wrong or exaggerate, and how did you know?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** Copilot exaggerated the risk of heavy enterprise-scale server downtime and high cloud infrastructure costs during our first semester. Because CertiForge is an MVP tested by a small group of BSCS/BSIT students at UPHSD Molino on free-tier hosting, massive traffic scaling is not an immediate threat compared to AI flashcard accuracy and RA 10173 data privacy.
- **Aahron Garcia (@Garcia-Aahron):** Copilot exaggerated the risk of copyright and licensing violations from uploaded study guides. It treated CertiForge like a public deck-sharing site that hosts and redistributes paid exam materials. We knew that was overstated because our app focuses on private, offline study using local Ollama models and personal CSV or Anki exports, not sharing user files publicly.
- **Hoby Ace Jericho Josol (@Milkfish1010):** The AI exaggerated PDF parsing as a first-semester blocker. CertiForge can start with pasted text and manual card entry, so parsing does not need to be perfect at launch. We know this from our current scope: the MVP must prove study flow and AI accuracy first, while broad PDF support can follow after user tests.
- **John Miko Sarsalijo:** In our `PROCESS.md` risk review, the risk of having to test across a huge compatibility matrix for PatchPilot or handle heavy infrastructure scale for CertiForge is overstated for where we are right now. Since our first users are classmates in our own lab at UPHSD Molino, we already know the specific setups and small user count we are supporting first.


### 3. What will your Scrum Master do if a task is stuck in In Progress for too long?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** As the Sprint 1 Scrum Master, if a card stays in In Progress past two days without updates, I will message the assignee to identify what is blocking them. Depending on the issue, I will pair them with another developer, break the task into smaller subtasks, or coordinate a scope adjustment with the Product Owner before the sprint deadline.
- **Aahron Garcia (@Garcia-Aahron):**a GitHub issue sits in In Progress past two 9:00 PM Messenger check-ins, Axeil (our Sprint 1 Scrum Master) will step in to pinpoint the blocker. For a coding issue, he will set up a quick pairing session or break the ticket into smaller tasks. If the workload is simply too heavy, he will talk to Hoby at least two days before the deadline to reassign or trim the scope.
- **Hoby Ace Jericho Josol (@Milkfish1010):** As Scrum Master, I will review the In Progress column at the start of each daily Scrum. If a task has no update for 24 hours, I will ask the assignee for one blocker and one next action. I will arrange a pair, split the task, or move it back to the backlog when it threatens the sprint goal.
- **John Miko Sarsalijo:** From a developer's side, if one of my tasks stays in `In Progress` for two days without movement, the Scrum Master will check in with me to figure out what is blocking it. Depending on the problem, we can pair up with another developer, split the card into smaller pieces, or coordinate with the Product Owner before it holds up the sprint.
