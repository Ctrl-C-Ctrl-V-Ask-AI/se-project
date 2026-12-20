## Working Agreement

### Sprint 1 Roles
- **Product Owner:** Hoby Ace Jerico Josol (@MilkFish1010)
- **Scrum Master:** Axeil Achia M. Escabal (@AxeilAchia-Escabal)
- **Developers:** Aahron Garcia (@Garcia-Aahron), John Miko Sarsalijo (@quopiem)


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
- **Hoby Ace Jerico Josol (@MilkFish1010):** Individuals and interactions over processes and tools will be the hardest for me as Product Owner. Managing tickets on GitHub and checking Messenger updates can easily turn into purely transactional tracking, which misses the nuance of what our classmates actually struggle with when testing CertiForge. I need to actively talk to both our developers and our student testers to clarify feature expectations before writing acceptance criteria.
- **John Miko Sarsalijo (@quopiem):** Working software over comprehensive documentation will be the hardest balance for me as a developer. Between lab checkpoints, process docs, and two-week sprints alongside other subjects, it is easy to spend too much time polishing docs instead of getting a working build out early for classmates to test.

### 2. Which risk did the AI get wrong or exaggerate, and how did you know?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** Copilot exaggerated the risk of heavy enterprise-scale server downtime and high cloud infrastructure costs during our first semester. Because CertiForge is an MVP tested by a small group of BSCS/BSIT students at UPHSD Molino on free-tier hosting, massive traffic scaling is not an immediate threat compared to AI flashcard accuracy and RA 10173 data privacy.
- **Aahron Garcia (@Garcia-Aahron):** Copilot exaggerated the risk of copyright and licensing violations from uploaded study guides. It treated CertiForge like a public deck-sharing site that hosts and redistributes paid exam materials. We knew that was overstated because our app focuses on private, offline study using local Ollama models and personal CSV or Anki exports, not sharing user files publicly.
- **Hoby Ace Jerico Josol (@MilkFish1010):** The AI exaggerated complex PDF parsing and multi-format file ingestion as a critical first-semester blocker. For our initial MVP, CertiForge only needs clean pasted text and manual card entry to validate our core study flow and quiz accuracy. We knew this from defining our Sprint 1 backlog scope—advanced document parsing can wait until after our first round of classmate usability tests.
- **John Miko Sarsalijo (@quopiem):** In our `PROCESS.md` risk review, the risk of having to test across a huge compatibility matrix for PatchPilot or handle heavy infrastructure scale for CertiForge is overstated for where we are right now. Since our first users are classmates in our own lab at UPHSD Molino, we already know the specific setups and small user count we are supporting first.

### 3. What will your Scrum Master do if a task is stuck in In Progress for too long?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** As the Sprint 1 Scrum Master, if a card stays in In Progress past two days without updates, I will message the assignee to identify what is blocking them. Depending on the issue, I will pair them with another developer, break the task into smaller subtasks, or coordinate a scope adjustment with the Product Owner before the sprint deadline.
- **Aahron Garcia (@Garcia-Aahron):** If a GitHub issue sits in In Progress past two 9:00 PM Messenger check-ins, Axeil (our Sprint 1 Scrum Master) will step in to pinpoint the blocker. For a coding issue, he will set up a quick pairing session or break the ticket into smaller tasks. If the workload is simply too heavy, he will talk to Hoby at least two days before the deadline to reassign or trim the scope.
- **Hoby Ace Jerico Josol (@MilkFish1010):** When Axeil flags a ticket that has been stuck in `In Progress` across two 9:00 PM check-ins, my job as Product Owner is to help unblock any product or scope bottlenecks. If a developer is stalled because acceptance criteria are unclear or a feature turned out too complex for the sprint, I will clarify the requirements immediately or trim non-essential edge cases so the team can still ship a working increment on time.
- **John Miko Sarsalijo (@quopiem):** From a developer's side, if one of my tasks stays in `In Progress` for two days without movement, Axeil as Scrum Master will check in with me to figure out what is blocking it. Depending on the problem, we can pair up with another developer, split the card into smaller pieces, or coordinate with Hoby as Product Owner before it holds up the sprint.

## Planning Reflection

### 1. Which estimate is your team least sure about, and why?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** I am least sure about `#20` (generating draft flashcards from pasted study notes, estimated at 8 points). Even after splitting source snippets and error flagging into `#21`, local Ollama models can return inconsistent JSON and run at different speeds across our laptops. Until we test real prompts in Sprint 2, the schema validation and manual fallback could easily take longer than we planned.
- **Aahron Garcia (@Garcia-Aahron):** I am least sure about `#19` (connecting to local Ollama and storing BYOK keys, estimated at 5 points). Our votes were split between 3, 5, and 8 because nobody has tested how a hosted Next.js app talks to a student's local Ollama server without hitting browser CORS issues or connection errors. Adding safe BYOK handling and a clear Test Connection check could easily push it past 5 points once we start coding it.
- **Hoby Ace Jerico Josol (@MilkFish1010):** I doubt our 8-point estimate for item 20, which builds draft flashcards from your pasted notes. Local Ollama models return broken JSON on different laptops, and we have not tested real prompts yet. If parsing fails often, writing checks and a manual backup path will push that work past 8 points.
- **John Miko Sarsalijo (@quopiem):** I am least sure about `#22` (the multiple-choice practice quiz, which we bumped from 3 to 5 points after checking the AI comparison). Generating three clean distractors when a deck has fewer than four cards and filtering out flagged AI cards adds edge cases that could take more testing time than expected.

### 2. Which risk in your register worries you most, and what will its owner do this sprint?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** As Sprint 1 Scrum Master, Risk `#3` (semester schedule overload) worries me most alongside Risk `#2` (RA 10173 privacy and account security). As the owner of Risk `#3`, I will enforce our 18-point Sprint 1 cap, monitor our 9:00 PM weekday Messenger check-ins, and step in to pair or adjust scope if more than two tickets are still in progress three days before the January 24 review.
- **Aahron Garcia (@Garcia-Aahron):** Risk `#2` (RA 10173 privacy violation or account security flaw) worries me most because `#13` is our very first Sprint 1 ticket and every deck and study feature depends on it. Since I own Risk `#2`, I will set up Supabase Auth to collect only email and password, require an explicit consent checkbox and privacy notice at sign-up, and lock down protected routes. I will also watch our PR reviews closely so no exposed keys or extra personal fields make it into the repo.
- **Hoby Ace Jerico Josol (@MilkFish1010):** Risk 1 worries me most because wrong AI flashcards teach you false facts during exam prep. As the owner of Risk 1, I will define acceptance rules this sprint so every card model reserves space for your source snippet and a flag button. That preparation lets you spot and report bad cards as soon as AI generation arrives in Sprint 2.
- **John Miko Sarsalijo (@quopiem):** Risk `#6` (local Ollama connection errors or BYOK API rate limits) worries me most because broken AI setup can frustrate testers right away. As the owner of Risk `#6`, I will keep manual deck and flashcard creation (`#14` and `#15`) completely independent of AI in Sprint 1, and add a clear "Test Connection" check with readable timeout and CORS errors when AI settings are built.

### 3. If Sprint 1 falls behind, what will your team cut or change first?
- **Axeil Achia M. Escabal (@AxeilAchia-Escabal):** If Sprint 1 falls behind, I will coordinate with Hoby to move `#17` (spaced-repetition difficulty rating and SM-2 scheduling, 5 points) to the top of Sprint 2 first. That still leaves us with a complete working Sprint 1 demo where students can sign up with privacy consent (`#13`), manage decks and flashcards (`#14`, `#15`), and finish an active-recall flip session (`#16`). We can then build the SM-2 scheduling logic cleanly in Sprint 2 instead of rushing buggy interval math.
- **Aahron Garcia (@Garcia-Aahron):** Before dropping a whole ticket, I would cut the extra polish inside `#15` and `#16` first, like keyboard shortcuts, fancy empty-state screens, and extra summary details, so the core login, deck, and card flow still ships. I would keep `#13` locked because auth and RA 10173 consent block every other protected screen. If we are still behind three days before January 24, we can keep the core rating buttons in `#17` working and push same-session "Again" re-queueing and timezone-safe due dates to Sprint 2.
- **Hoby Ace Jerico Josol (@MilkFish1010):** If Sprint 1 slips, I will move item 17, worth 5 points for spaced-repetition scheduling, into Sprint 2. You will still get a working app where you sign up with privacy consent, build decks, and flip through cards. Cutting extra UI polish in items 15 and 16 first also protects our January 24 demo without rushing broken interval math.
- **John Miko Sarsalijo (@quopiem):** If Sprint 1 falls behind, I would first cut extra UI polish in `#15` and `#16` (like keyboard shortcuts and styled empty states) and move `#17` (SM-2 rating and interval scheduling) to Sprint 2 if needed. That still leaves a working Sprint 1 build where students can sign up with privacy consent (`#13`), manage decks and cards (`#14`, `#15`), and run an active-recall session (`#16`) by January 24.
