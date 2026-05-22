# 03 — Connectors (tools to add)

Connectors (MCP servers) give the assistant access to outside services — documentation, research, file storage, task tracking. You don't need many. A beginner lab runs fine on two or three; add more only when you have a concrete reason.

> Connect tools through the app's connector settings. Only connect accounts you own, and use a dedicated account for your study work if you want clean separation from your personal life. The assistant guides the setup; you do the actual sign-in.

---

## Add in this order

### Tier 1 — start here (free, high value)

| Connector | Why it earns its place |
|---|---|
| **Web search / research** (e.g. an Exa-style search connector) | Pulls current, real information so study material isn't stuck at the model's training cutoff. Essential for "what's on the current exam objectives?" |
| **Microsoft Learn docs** | Authoritative, free documentation for Azure / Microsoft security tooling — heavily relevant to SOC and cloud-security paths. |
| **A docs/knowledge connector for your target stack** | Whatever ecosystem your certs lean on (cloud provider docs, vendor docs). Keeps explanations grounded in primary sources. |

### Tier 2 — add when you start producing work

| Connector | Why |
|---|---|
| **A task tracker** (Linear, Notion, or similar) | Turns "I should study" into tracked, checkable tasks. Helpful once you have a real plan with deadlines. |
| **A notes/wiki tool** (Notion or similar) | If you prefer your notes in a web app instead of local markdown. Optional — local files work great. |
| **Cloud file storage** (Drive, etc.) | Back up your lab and share sanitized portfolio pieces. |

### Tier 3 — only when relevant to a specific project

| Connector | When |
|---|---|
| **A hosting / edge platform** (Cloudflare, etc.) | When you build something to deploy. |
| **A model hub** (Hugging Face, etc.) | If your path moves toward AI security and you need to pull models/datasets for hands-on work. |

---

## Principles

- **Start minimal.** Two connected tools you actually use beats ten you connected once and forgot.
- **Own the account.** Connect only services you control. Consider a separate email for your study accounts so your learning footprint is clean and portable.
- **Least privilege.** Grant the narrowest access that does the job. You can always expand later.
- **You handle auth.** Sign-in, OAuth approvals, and any payment are yours to perform. A connector setup should never involve pasting a password into chat.

---

## What you do *not* need to start

You don't need a SIEM license, a cloud subscription, or paid tooling to begin. Foundations (networking, OS, security concepts) need almost nothing but documentation and your own effort. Add paid infrastructure when a specific project demands it — not before.

Next: [04 — Accountability system](04_accountability_system.md).
