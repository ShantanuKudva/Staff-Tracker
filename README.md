# CS Mastery Tracker

A single-file, offline-first web app for tracking your way through a 12-month
software-engineering learning roadmap — from language foundations all the way to
distributed systems, cloud, and AI engineering. It ships as one self-contained
`index.html` with a Notion-style interface, no build step, no server, and no
account.

> The repository directory is named `Staff-Tracker`, but the application inside
> is a **Computer Science / engineering mastery tracker** (localStorage namespace
> `csmastery_v3`).

## Quick start

```bash
# Just open the file — that's the whole install.
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows
```

There is nothing to build and nothing to run. `index.html` is a fully bundled
artifact (~330 KB) that unpacks itself in the browser and renders a React app.
Everything works from `file://`, so you can keep it on a USB stick, email it to
yourself, or drop it in any static host.

Because all your progress is stored in the browser's `localStorage`, use the
**Export** feature (see [Settings](#settings--your-data)) to move data between
browsers or machines.

## What it does

The app organizes a full self-study curriculum into **sections → weeks →
concepts**, and lets you track your mastery of each concept as you go.

### Sections

Fifteen sections span roughly twelve months (with a few that run in parallel):

| Section | Approx. timeline |
| --- | --- |
| 🧬 Foundations & Languages | Months 1–3 |
| 📦 Data Structures & Algorithms | Months 2–5 |
| 🧮 Computer Architecture | Months 2–4 |
| 🖥️ Operating Systems | Months 3–4 |
| 🌐 Networking | Months 4–5 |
| 🗄️ Databases | Months 5–6 |
| ⚙️ Backend Engineering | Months 6–7 |
| 🕸️ Distributed Systems | Months 7–9 |
| ☁️ Cloud Engineering | Months 8–9 |
| 🤖 AI Engineering | Months 9–11 |
| 📐 System Design | Months 10–11 |
| 🛠️ Projects | Months 3–12 (ongoing) |
| 🎯 Interview Prep | Months 11–12 |
| 🌱 Open Source | Months 6–12 (ongoing) |

### Concepts

Each week contains a set of concepts (TCP, UDP, QUIC, HTTP, DNS, recursion,
trees, graphs, shortest paths, dynamic programming, heaps, sorting, concurrency,
scheduling, B+ trees, LRU caches, Raft, replication, containers, orchestration,
infrastructure-as-code, observability, embeddings, RAG, sharding, MVCC, epoll,
Kubernetes, and more).

Every concept carries a **mastery status** you cycle through:

- ⚪ **Not started**
- 🟡 **In progress**
- 🟢 **Mastered**

A handful of flagship concepts (**TCP, UDP, QUIC, B+ trees, LRU, Raft**) have
rich, bespoke deep-dive pages that include:

- **Learning objectives** — what you should be able to explain when done
- **Why it matters** — the motivation behind the topic
- **Topic breakdown** — the sub-ideas to work through
- **A build project** — something concrete to implement (e.g. "a TCP echo
  server," "a UDP ping/pong that survives dropped packets")
- **Curated resources** — RFCs, guides, and references worth reading

## Features

- **📊 Dashboard** — overall progress, counts per status, and a **daily streak
  tracker** (current streak, best streak, and a per-day activity strip) to keep
  momentum.
- **🗂️ Two views** — a **gallery** (card) view and a **table** view, grouped by
  section.
- **⌘ Command palette** — press `Cmd/Ctrl + K` to jump to any concept, section,
  or action.
- **📚 Resources library** — a consolidated list of all curated links across the
  curriculum.
- **🌓 Light / dark theme** — toggle in settings; your choice is remembered.
- **🧭 Sidebar navigation** — a collapsible tree of sections and weeks with
  breadcrumbs.

## Settings & your data

The **Settings** page exposes **Export · Import · Reset**:

- **Export** — download your progress as a JSON backup file.
- **Import** — restore from a previously exported JSON file.
- **Reset** — clear all progress on this device.

All state — concept progress, theme, current view, grouping, and streak — is
persisted locally under the `localStorage` key `csmastery_v3`. Data lives only in
the browser on the current device; it is never uploaded anywhere. Clearing your
browser data (or using a different browser/machine) starts you fresh, so keep an
exported backup if the history matters to you.

## How it's built

`index.html` is a **self-unpacking bundle**, not hand-written source. It contains
three embedded payloads:

1. **Manifest** — base64-encoded, gzip-compressed assets (including the app's
   JavaScript runtime), decoded in the browser via `DecompressionStream` into
   blob URLs.
2. **Template** — the app's HTML markup plus its application script.
3. **Runtime** — a small React-based renderer (`dc-runtime`) that mounts the app
   into `#root`.

On load, a small bootstrap script (visible at the top of `index.html`) decodes
the assets, rewrites asset references to blob URLs, injects the template, and
boots the React app. A loading indicator ("Unpacking…") shows progress, and any
runtime errors surface in an on-page error panel.

Because of this structure, you generally **edit the app upstream and regenerate
the bundle** rather than editing `index.html` by hand.

## Browser support

Requires a modern browser with JavaScript and the `DecompressionStream` API
(Chrome/Edge 80+, Firefox 113+, Safari 16.4+). A `<noscript>` notice is shown if
JavaScript is disabled.

## License

No license file is currently included. Add one if you intend to share or
distribute this project.
