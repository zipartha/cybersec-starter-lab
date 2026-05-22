# 02 — Folder structure

A consistent folder layout is what lets the assistant (and future-you) find things months later. Below is a layout that's worked well. Recreate it inside your selected workspace folder — or copy the [templates/](../templates/) directory as a starting point.

You don't need every folder on day one. Start with `00_Profile/` (your tracking system) and add the rest as you generate content.

---

## The layout

```
CyberLab/
├── 00_Profile/            <- YOUR records. The single most important folder.
│   ├── AUDIT_TRAIL.md         append-only master log of everything you do
│   ├── HOURS_LEDGER.csv       date | category | hours | description
│   ├── SKILLS_MATRIX.csv      skill | last practiced | self-rating | evidence
│   ├── CERT_PROGRESS.md       per-certification tracking
│   ├── TIMELINE.md            locked dates and milestones
│   └── WeeklyReports/         one short retrospective per week
│
├── 01_Certs/              <- study material organized by exam
│   └── <CertName>/
│       ├── study_guide.md
│       ├── quick_reference.md
│       ├── practice_questions.md
│       └── flashcards/        spaced-repetition decks (CSV)
│
├── 02_Projects/           <- hands-on labs and portfolio work
│   └── <project_name>/
│       └── lab_guide.md
│
├── 03_Frameworks/         <- foundational knowledge, organized by topic
│   └── <topic>/
│       └── notes.md
│
├── 04_Tools/              <- tool cheat-sheets and playbooks
│   └── playbooks/
│
├── 05_Detections/         <- detection rules you write (Sigma/KQL/SPL/YARA)
│   └── drafts/
│
├── 08_Interviews/         <- interview question bank you can answer cold
│   └── qbank.md
│
└── 11_Intel/              <- threat intel notes and briefings
    └── strategic/
```

---

## Why it's split this way

- **`00_Profile/` is sacred.** It's the difference between "I think I've learned a lot" and "here is documented proof of what I've learned." Everything else can be rebuilt; this is the record.
- **Certs vs Frameworks.** Cert folders are exam-specific. Framework folders hold knowledge that outlives any single exam (networking, OS internals, cloud) — you'll reuse them across multiple certs.
- **Projects and Detections are your portfolio.** When you apply for jobs, these folders are where your *evidence of doing* lives, not just evidence of studying.
- **Interview bank from day one.** Every concept you learn, turn into a question you should be able to answer out loud. Fill `08_Interviews/qbank.md` as you go and you'll never start interview prep from scratch.

---

## A rule that keeps it useful

When the assistant creates something, have it (a) save to the right folder and (b) log it in `00_Profile/`. A folder full of files nobody recorded is just clutter; a folder backed by an audit trail is a portfolio.

Next: [03 — Connectors](03_connectors.md).
