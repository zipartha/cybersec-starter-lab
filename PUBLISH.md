# How to publish this on GitHub

You're publishing under your own GitHub account, so these final steps are yours to run — an AI assistant can't (and shouldn't) log into your account or push on your behalf. It's a 5-minute job. Pick whichever path fits you.

---

## Before you publish — the 30-second safety check

This template ships with **zero personal data** on purpose. If you've added any of your own real info (email, full name, exam dates, employer, scores), make sure it's only in a *separate private folder*, not in this repo. Quick scan from inside the repo folder:

```bash
grep -ri -E "your-email@|your real name|@gmail" .
```

If that returns anything you don't want public, remove it before pushing. GitHub history is forever.

---

## Path A — GitHub website (easiest, no command line)

1. Go to https://github.com/new and create a new **public** repository (suggested name: `cybersec-starter-lab`). Don't add a README — you already have one.
2. On the new empty repo page, click **uploading an existing file**.
3. Drag in the contents of this folder (the `README.md`, `docs/`, `templates/`, `LICENSE`, etc.).
4. Write a commit message like `Initial commit: cybersecurity starter lab` and click **Commit changes**.

Done. That's a real public repo with your first commit.

---

## Path B — Command line (teaches you the real workflow)

From inside this folder:

```bash
git init
git add .
git commit -m "Initial commit: cybersecurity starter lab"
git branch -M main
```

Then create an empty **public** repo at https://github.com/new (no README), copy its URL, and:

```bash
git remote add origin https://github.com/<your-username>/cybersec-starter-lab.git
git push -u origin main
```

You'll be asked to authenticate. GitHub no longer accepts your account password here — use a **Personal Access Token** (GitHub → Settings → Developer settings → Personal access tokens) or the GitHub CLI (`gh auth login`). Enter your own credentials directly; never paste them into a chat with an AI assistant.

---

## After it's live

- Add a short, honest repo description and a few topics/tags (`cybersecurity`, `soc-analyst`, `study-guide`, `beginners`).
- Pin it on your GitHub profile so it's the first thing people see.
- As you progress, link your own (sanitized) write-ups and projects from the README. A repo that visibly grows over months is a stronger signal than a polished one that never changes.
