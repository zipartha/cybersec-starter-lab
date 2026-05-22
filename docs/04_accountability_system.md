# 04 — The accountability system

This is the part of the lab that actually changes outcomes. Anyone can collect study material. Almost nobody keeps an honest record of what they did and what stuck. That record is your superpower — in interviews, in self-correction, and in not lying to yourself.

The system is five files in `00_Profile/`, plus a set of operating rules the assistant follows.

---

## The five files

### `AUDIT_TRAIL.md` — the master log
An **append-only** journal. Every study session, every quiz, every plan change gets a dated entry. You never delete or rewrite history; if something changes, you add a correction note below the original. Append-only is the whole point — it makes the record trustworthy *because* you can't quietly clean it up.

### `HOURS_LEDGER.csv`
`Date, Category, Subcategory, Hours, Description`. One row per work block. This is how you answer "how much have I actually put in?" with a number instead of a feeling. It also reveals patterns — like 18-hour days that produce nothing, or a week of zeros you'd otherwise forget.

### `SKILLS_MATRIX.csv`
`Skill, Last_Practiced_Date, Self_Rated_Competence_1_to_5, Evidence_Link`. The rule that makes this honest: **you only raise a rating after you've proven the skill with active recall — not after you've watched a video about it.** A rating backed by "I scored 8/10 on a cold quiz" is real. A rating backed by "I read the chapter" is fiction.

### `CERT_PROGRESS.md`
One section per certification: target date, booked date, study hours, practice-test scores by date, weak domains, cost. Your readiness dashboard for each exam.

### `TIMELINE.md`
The single source of truth for dated milestones — exam dates, deadlines, any hard date like a move or job start. Change a date only with a correction note, so you can see your own slippage honestly.

---

## Operating rules (give these to your assistant)

Paste something like this into your lab's setup notes so the assistant maintains the system the right way:

1. **Append-only.** Never delete or overwrite log history. Corrections are new entries, not edits.
2. **Never invent.** Don't log work that didn't happen or advance a "last practiced" date without real practice. An empty cell is more honest than a fabricated one.
3. **Exposure is not retention.** Rate a skill from what I can *recall and apply*, not from what I've been shown. Default ratings low.
4. **Surface anomalies.** If the data shows something concerning — marathon sessions, no validated retention, deadlines quietly slipping, the same concept missed twice — say so plainly. I built this system to keep me honest; do that even when it's uncomfortable.
5. **Test, don't just teach.** Regularly quiz me cold and record the score, good or bad. A bad score I can see is worth more than a good feeling I can't.
6. **Log everything material.** Every session, quiz, plan change, and deliverable gets recorded in the audit trail.

---

## Why this matters more than it looks

A few months in, this system answers questions you genuinely can't answer otherwise:

- *"What have I actually done in the last 90 days?"* → open one document.
- *"Am I ready for this exam?"* → look at your practice scores, not your nerves.
- *"Why do I keep failing this topic?"* → because the record shows you've missed it three times and never drilled it.

The discipline is uncomfortable at first because it removes the comfort of vague progress. That discomfort is the feature.

Blank, copy-ready versions of all five files are in [../templates/00_Profile/](../templates/00_Profile/).

Next: [05 — Study method](05_study_method.md).
