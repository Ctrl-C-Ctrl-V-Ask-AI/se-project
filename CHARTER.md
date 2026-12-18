# Project Charter: CertiForge

## Vision
For BSCS/BSIT students and IT exam candidates who spend hours manually turning dense study guides into flashcards or run into paywalls on study apps, CertiForge is an open-source web app that turns study notes into source-checked flashcards and spaced-repetition practice sessions. Unlike Quizlet or paid exam banks, it keeps core study modes free, supports private local Ollama or BYOK AI generation, and lets users export their decks anytime.

## Users
- BSCS and BSIT students at UPHSD Molino preparing for technical coursework exams and entry-level IT certifications such as CompTIA, CCNA, and AWS (to confirm)
- Junior IT professionals and self-taught learners reviewing internal technical documentation who want private, portable study tools (to confirm)

## MVP scope
In scope:
- User accounts (sign up, login, logout) with RA 10173 privacy notice, consent checkbox, and account deletion (to confirm)
- Manual deck and flashcard creation, editing, exam-domain tagging, and deletion (to confirm)
- Spaced-repetition study session mode (flip cards, rate recall difficulty, track review intervals) (to confirm)
- AI flashcard generation from pasted study text using local Ollama or a user-provided API key, with source-text references and a flag/edit option for wrong cards (to confirm)
- Multiple-choice practice quiz mode with immediate feedback and weak-domain progress tracking (to confirm)
- Deck export to CSV and Anki-compatible format so users keep ownership of their notes (to confirm)

Out of scope (for now):
- Complex PDF, slide deck, or scanned-image OCR parsing (MVP accepts pasted text and manual entry only)
- Public deck marketplace or community sharing of uploaded study guides
- Native Android and iOS mobile apps (responsive web browser only)
- Multiplayer study rooms, leaderboards, and social gamification features

## Success criteria
- At least 5 BSCS/BSIT classmates at UPHSD Molino create a deck, finish a 10-card study session, and export the deck to CSV without asking the team for help.
- At least 85% of AI-generated cards produced from pasted study notes match the source material accurately during testing, and 100% of generated cards show their source snippet and a working edit/flag control.
- Zero exposed secrets, plaintext passwords, or unconsented personal data fields are found during our pre-release RA 10173 security and privacy check.

## Constraints
- Deadline: February 21, 2027 (end of Sprint 3)
- Team: 4 members, roughly 6 to 8 hours per week each
- Tools: Next.js (TypeScript) with Tailwind CSS, Supabase (PostgreSQL and Auth), Ollama / BYOK LLM API, GitHub Actions, and Vercel free-tier hosting
