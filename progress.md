# Learning progress

Personal log for **AI Engineering from Scratch**. One row per session or completed lesson.
Agents can read this for context; the course tutor skill officially uses `LEARNING.md` when you run `start-learning` / `learn`.

## Lessons completed

| Date       | Phase | #  | Lesson | Type  | Path | Notes |
|------------|-------|----|--------|-------|------|-------|
| 2026-12-07 | 11    | 01 | [Prompt Engineering: Techniques & Patterns](phases/11-llm-engineering/01-prompt-engineering/) | Build | `phases/11-llm-engineering/01-prompt-engineering` | Read lesson + `main.ts`; live Gemini wiring in fork |

## Daily log

Short journal: what you did today, blockers, next intent. Add a row even on light days (review, quiz only).

| Date       | Focus | Time (opt.) | Done today | Next |
|------------|-------|-------------|------------|------|
| 2026-12-07 | Phase 11 — LLM Engineering | | Completed Lesson 01 (prompt patterns, test harness, provider formatters) | Lesson 02 Few-Shot, CoT, Tree-of-Thought |

---

## How to use this file

1. **After each lesson:** append one row to **Lessons completed** (date, phase, lesson #, link, one-line note).
2. **End of day:** append one row to **Daily log** (even if you only read or ran code).
3. **Optional columns** you can add later: quiz score (`N/M`), artifact shipped (`outputs/…`), repo commit.

## Suggestions (what works well)

| Approach | Best for |
|----------|----------|
| **`progress.md` (this file)** | Human-readable diary, daily habit, Git history on your fork |
| **`LEARNING.md`** | Official plan + tutor (`Use learn`); run **`Use start-learning`** once to generate it |
| **Phase quiz** | After finishing a phase: **`Use check-understanding 11`** when Phase 11 is done |
| **Git commits** | Tie code labs to progress (`feat(phase-11): prompt-engineering gemini live`) |
| **Lesson URL** | [Lesson viewer](https://aiengineeringfromscratch.com/lesson?path=phases/11-llm-engineering/01-prompt-engineering) for quick reopen |

**Tip:** Keep **Lessons completed** stable (one row per lesson). Use **Daily log** for multiple sessions on the same day or refactor days without duplicating lesson rows.