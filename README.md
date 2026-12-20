# Quizz Tool

Offline study app for LLM-generated question pools. One file, no install: open `index.html` in a browser.

## Workflow

1. Copy the generation prompt from **Format & prompts** (or [FORMAT.md](FORMAT.md)), fill in exam and topic, and give it to Claude or another LLM, optionally with your notes.
2. Save the output as a `.txt` file and import it (button, drag and drop, or paste).
3. Select one or more pools, filter by tag and difficulty, pick count, selection mode, correction mode and timer, then start.
4. On the results page, copy or download the export (missed and flagged questions only) and give it to the LLM with the follow-up prompt.

## Features

- Question types: single choice, multiple select, true/false, ordering, matching
- Corrections after each question or at the end (exam mode)
- Optional countdown timer, auto-submit when it runs out
- Flag for review; the submit dialog lists flagged and unanswered questions
- Explanations shown when you answer wrong or flag a question
- Results by tag and difficulty, review filtered by wrong / flagged / all, "retry missed"
- Library of pools, merged without duplicates; session history
- Optional spaced repetition (Leitner boxes: 1, 3, 7, 14, 30 days); missed questions come back first
- Keyboard: 1-9 select, arrows navigate, F flag, Enter check/next
- Data lives in browser local storage; use Backup / Restore on the home page to keep a copy

Sample pool: [samples/security-plus-sample.txt](samples/security-plus-sample.txt)
