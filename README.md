# Open Knowledge Format (OKF), Explained

> Stop re-explaining your company to every new agent. Write the knowledge down once, in a format any of them can read.

A plain-language explainer of Google Cloud's **Open Knowledge Format (OKF)** — the Apache-licensed spec that turns scattered institutional knowledge into a folder of Markdown files in Git. This repo includes an interactive flow diagram, a walkthrough of the format, and a distilled reference so you can go from "never heard of it" to "I could draft my first bundle" in one sitting.

> **Note:** This is an independent, unofficial explainer for learning and sharing. It is not affiliated with or endorsed by Google. For the canonical spec, always defer to Google's official OKF repository and documentation.

<p align="center">
  <img src="preview.png" alt="OKF flow diagram: scattered sources collapse into one Markdown file per concept, which every agent can read" width="820">
</p>

---

## The 30-second version

Modern AI agents are great at *doing* things and bad at *knowing* things. The institutional memory a tenured employee carries — which metric definition is canonical, what a column really means, which runbook applies in the EU — lives scattered across Confluence, Notion, Slack, code comments, and people's heads. So every agent you build rediscovers the same facts from scratch.

OKF fixes this with something almost boringly simple:

- **No database. No vectors. No platform to log into.**
- An OKF knowledge base is **a folder of Markdown files in a Git repository**.
- Each file describes **exactly one thing** — one table, one metric, one runbook.
- A tiny YAML block sits on top; the **only required field is `type`**.
- Agents read a file like a new hire reading the handbook. **No retrieval pipeline required.**

If **MCP** is the socket that connects an agent to your tools, **OKF is the knowledge that flows through it.**

---

## What's in this repo

| File | What it is |
| --- | --- |
| [`okf-flow-diagram.html`](./okf-flow-diagram.html) | Self-contained, light-themed interactive diagram of how OKF works. Open it in any browser. |
| [`preview.png`](./preview.png) | Static render of the diagram (used above; good for embedding elsewhere). |
| `transcript.md` | Source transcript the explainer was built from. |
| `README.md` | You are here. |

> Rename these to match your actual filenames if they differ.

---

## Anatomy of an OKF document

Every OKF file has two parts: a **YAML metadata block** and a **free-form Markdown body**.

```markdown
---
type: bigquery_table        # the ONLY required field
title: Orders               # recommended, optional
description: Canonical order ledger
resource: bq://prod.core.orders
tags: [core, revenue]
updated: 2025-06-01
---

# Orders

The canonical order ledger. One row per confirmed order.

- **Grain:** one row per `order_id`
- **Join path:** `orders.customer_id → customers.id`

Foreign key → [customers.md](./customers.md)
Feeds the metric → [active_users.md](../metrics/active_users.md)
```

**Metadata rules**

- `type` is the single required field. It's a short label you invent — `metric`, `runbook`, `playbook`, `bigquery_table`. Agents use it to route, filter, and decide what they're looking at. Nothing is centrally registered.
- Five fields are *recommended* but optional: `title`, `description`, `resource` (a link to the real asset), `tags`, and a timestamp.
- You can add your own keys. A good reader keeps the ones it doesn't recognize.

**The body** is just Markdown — a schema for a table, the exact formula for a metric, the steps for a runbook. Written for humans and machines at once.

**The graph** — Documents link to each other with ordinary Markdown links. A foreign key points to the customer file; a metric points to the table it's built on. Together they form a navigable graph of your whole business.

---

## Bundles & progressive disclosure

A collection of OKF documents is called a **bundle** — simply a directory tree that mirrors how your team already thinks.

```
my-bundle/
├── index.md                 # table of contents for the bundle
├── log.md                   # optional changelog, newest first
├── datasets/
│   └── core/
│       ├── index.md
│       └── orders.md
└── metrics/
    ├── index.md
    └── active_users.md
```

- **Index files** let an agent read a table of contents *first* and decide what's worth opening — instead of pulling every file into its context window. This is called **progressive disclosure**.
- **Version control is the point.** The bundle is managed like code: kept in Git, reviewed in pull requests, with a full history of every change.
- **The spec is forgiving.** A consumer *must* tolerate a broken link, an unknown field, or a type it's never seen. Real knowledge is always half-finished, so OKF is built to keep working while it grows.

---

## Where OKF fits (vs. a wiki, RAG, and MCP)

| | What it is | How OKF relates |
| --- | --- | --- |
| **Wiki** | Prose written for humans, locked inside Confluence/Notion | OKF is the same knowledge in a **machine-first, portable** shape that travels anywhere |
| **RAG** | Fuzzy search over chunks you *hope* are relevant | OKF is **curated, structured facts** an agent navigates on purpose. You can still use both. |
| **MCP** | The connections, tools, and live data | OKF **completes** MCP — it supplies the *meaning* those tools operate on. Socket vs. content. |

**Rule of thumb:** OKF is for **stable expertise** — definitions, schemas, the hard-won "how it really works." For anything that changes more than once a month (live inventory, today's prices), keep it behind an **API**, not a document.

---

## How to start

1. **Pick one painful domain** — the area where agents keep re-deriving the same context.
2. **Draft the documents** — by hand, or with Google's reference enrichment agent (point it at a BigQuery dataset and it drafts an OKF doc per table, then fills in schemas, join paths, and citations).
3. **Curate with the people who actually know.** The machine types; humans keep the truth.
4. **Link them together** into a graph.
5. **Commit it to a repo**, review in PRs, and point an agent at it.

---

## Design principles behind the spec

1. **Minimally opinionated** — exactly one required field.
2. **Producer and consumer are independent** — either side can evolve without breaking the other.
3. **A format, not a platform** — no SDK, no account, no lock-in. It's just files: readable in any editor, renderable on GitHub, shippable as a zip, diffable in a PR. No vendor owns your company's knowledge.

---

## Honest limits

- **It's v0.1** — a starting point in Google's own words, not a finished standard.
- **Adoption is early.**
- **It doesn't keep itself fresh** — pair stable OKF docs with live APIs for anything volatile.

The core idea is right, and it's overdue: manage your institutional knowledge like the asset it actually is.

---

## Resources

- **Official OKF spec & repository** — search "Google Cloud Open Knowledge Format" for the canonical source.
- **MCP (Model Context Protocol)** — the complementary spec for connecting agents to tools and live data.

---

## License

The explainer content in this repo is released under the [MIT License](./LICENSE) — use it, remix it, share it.

> OKF itself is published by Google Cloud under the Apache 2.0 license. This repository is an independent explainer and is not an official Google project.

---

<p align="center"><em>Write it once, and every agent finally knows your business.</em></p>
