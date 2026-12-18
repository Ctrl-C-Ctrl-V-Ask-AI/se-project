# AI Usage Log:

## Entry 1 - Week 2 Risk Review

**Tool:** GitHub Copilot Chat

**What I asked:**  
Ask an AI assistant to list the eight biggest risks for a team of four to five students building each project idea in one semester. Include technical, people, schedule, and legal or privacy risks.

**What it gave me:**  
Eight risk candidates for CertiForge and eight for PatchPilot. The list covered AI accuracy, security, privacy, schedule, team skills, environment differences, and deployment.

**What was wrong or missing:**  
The initial list did not clearly cover sensitive data inside uploaded CertiForge documents or the effect of PatchPilot fixes on shared lab machines. The team added both as missed risks.

**How I checked it:**  
The team reviewed every AI risk, marked each one Agree, Disagree, or Unsure, and wrote a reason. We checked the privacy claims against RA 10173 and confirmed which idea would collect personal data.

**What I changed:**  
We added the two missed risks, marked the top three risks for each idea, and wrote one reduction for each top risk. We added the reviewed tables and privacy decision to PROCESS.md.

## Entry 2 - Week 3 Estimate Comparison

**Tool:** Gemini (Antigravity AI Assistant)

**What I asked:**  
Gave the AI assistant the titles and descriptions of 10 CertiForge backlog items (including our reference item `#14` set to 2 story points) without our team estimates, and asked it to estimate each remaining item using Fibonacci points (1, 2, 3, 5, 8, 13, or 21) with one reason per estimate.

**What it gave me:**  
Story point estimates and short justifications for all 10 backlog items, matching our team on 3 items (`#15`, `#16`, `#21`) and differing on 6 items (`#13`, `#17`, `#19`, `#20`, `#22`, `#24`).

**What was wrong or missing:**  
The AI assumed full FSRS algorithm complexity for `#17` (overestimating at 8 vs. our 5), underestimated local Ollama JSON parsing instability on `#20` (5 vs. our 8), and missed the RA 10173 privacy consent and route-guard work required in `#13` (3 vs. our 5).

**How I checked it:**  
The team compared every AI estimate against our planning poker results, our `CHARTER.md` MVP scope, and our real tool constraints (Supabase Auth, SM-2 intervals, and local Ollama models), then documented the comparison and 3 biggest gaps in `ESTIMATES.md`.

**What I changed:**  
We agreed with the AI on `#22` (multiple-choice practice quiz) because it caught edge cases for small decks (<4 cards) and filtering flagged AI cards, so we updated `#22` from 3 to 5 points on the Project Board. We kept all other estimates unchanged (including our 18-point Sprint 1 plan) and recorded the full comparison and reasoning in `ESTIMATES.md`.
