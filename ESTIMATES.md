# Estimates

Reference item: #14 Student can create, rename, and delete study decks = 2 points

| Item | First votes | Final | What the discussion uncovered |
|------|-------------|-------|-------------------------------|
| #13 | 3, 5, 5, 8 | 5 | Not just a basic login form—we also need the RA 10173 consent checkbox, privacy notice text, and protected route guards in Supabase Auth. |
| #15 | 2, 2, 3, 5 | 3 | Needed inline validation for blank front/back fields, deck card count updates, and clean empty-state handling after deletion. |
| #17 | 3, 5, 8, 5 | 5 | Standard SM-2 interval math is manageable, but storing timezone-safe due dates and re-queuing "Again" cards in the same session adds testing work. |
| #19 | 3, 5, 8, 8 | 5 | Connecting a hosted web app to a student's local Ollama server involves CORS/localhost checks plus safe BYOK key storage and a working Test Connection button. |
| #20 | 5, 8, 13, 8 | 8 | One member voted 13 when it included source snippets and error flagging; we split those into #21 so #20 covers only generation, JSON validation, privacy warning, and manual fallback. |
| #21 | 3, 5, 5, 8 | 5 | Requires extra database fields for source snippets and flagged state, plus ensuring flagged cards stay hidden in practice quizzes until resolved. |
| #22 | 2, 3, 5, 3 | 3 (updated to 5 after AI check) | Initial team vote focused on basic 4-choice rendering; after reviewing AI feedback we updated this to 5 to cover small-deck distractor fallbacks (<4 cards) and filtering flagged cards. |
| #26 | 2, 3, 5, 3 | 3 | Needs typed confirmation and verified cascade deletion across user auth records, decks, flashcards, and quiz logs for RA 10173 compliance. |

## AI comparison

| Item | Team | AI | Who is closer, and why? |
|------|------|----|-------------------------|
| #14 | 2 | 2 | Reference item (same baseline for both team and AI). |
| #13 | 5 | 3 | Team is closer—AI treated this as a boilerplate login page and missed our RA 10173 consent banner, privacy copy, and route-protection checks. |
| #15 | 3 | 3 | Tied—standard CRUD with form validation and live count updates. |
| #16 | 3 | 3 | Tied—card flip interaction, keyboard shortcut, progress counter, and summary screen. |
| #17 | 5 | 8 | Team is closer—AI assumed we were implementing full FSRS optimization with custom analytics, whereas our MVP uses straightforward SM-2 intervals. |
| #19 | 5 | 3 | Team is closer—AI underestimated local Ollama CORS/connectivity quirks and keeping BYOK keys out of client logs. |
| #20 | 8 | 5 | Team is closer—AI assumed clean JSON from a single API call, but smaller local Ollama models often return malformed output that needs validation and a manual fallback. |
| #21 | 5 | 5 | Tied—storing source snippets alongside cards and toggling flagged status across study and quiz views is medium effort. |
| #22 | 3 (updated to 5) | 5 | AI is closer—it caught that generating 3 distractors fails when a deck has fewer than 4 cards and requires excluding flagged AI cards. |
| #24 | 3 | 2 | Team is closer—IT flashcards often include commas, quotes, and multiline CLI commands that break naive CSV/TSV exports unless carefully escaped. |

### 3 Biggest Gaps
1. **#17 Spaced-repetition rating (Team: 5 vs. AI: 8):** The AI overestimated by assuming we were building full FSRS parameter tuning and retention charts. Our team is implementing standard SM-2 scheduling first, which fits cleanly in 5 points.
2. **#20 Generate draft flashcards from pasted notes (Team: 8 vs. AI: 5):** The AI treated prompt-to-card generation as a simple wrapper around a hosted LLM. It missed that our local Ollama target frequently produces inconsistent JSON formatting, so we need strict schema checks, timeout handling, and a reliable fallback path.
3. **#22 Multiple-choice practice quiz (Team: 3 vs. AI: 5):** Our team initially underestimated the edge cases around building 3 unique distractors when a new deck has fewer than 4 cards and filtering out flagged AI cards. The AI caught this gap cleanly.

### Team Decision
After reviewing the comparison, we **updated #22 from 3 to 5 points** on the Project Board to reflect the extra distractor and edge-case testing work. We kept all other estimates—including every Sprint 1 item (#13 to #17, totaling 18 points)—unchanged because the team has clearer context on our RA 10173 scope, SM-2 choice, and local Ollama constraints, so `SPRINT1.md` totals did not need to change.
