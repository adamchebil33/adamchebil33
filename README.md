# Hi, I'm Adam Taieb Chebil

Software engineering student at EPI (Sousse, Tunisia), graduating in June 2027. I build real-time, full-stack web apps in **TypeScript** and **Python**. The parts I enjoy most are sync between users, access control, and making heavy work run fast in the browser.

**Open to software engineering internships and new-grad roles.**
[LinkedIn](https://www.linkedin.com/in/adamchebil33/) · [adamtaieb.chebil@gmail.com](mailto:adamtaieb.chebil@gmail.com)

---

## Projects

### Inkspace: real-time multiplayer whiteboard
**[Live demo](https://inkspace.adamchebil.workers.dev)** · [Code](https://github.com/adamchebil33/inkspace)
`TypeScript` `React` `Yjs (CRDT)` `WebSockets` `Cloudflare Workers` `Durable Objects` `SQLite` `Playwright`

Open a link and draw together. There are no accounts, you see everyone's cursors live, and simultaneous or offline edits merge instead of overwriting each other.

- Wrote the Canvas 2D renderer and editor from scratch, with no canvas library. Skipping off-screen shapes cut draw time for 5,000 shapes from 131 ms to about 21 ms when a tenth of the board is in view
- Built my own WebSocket sync client with backoff and jitter on reconnect. Batching edits every 50 ms cut messages per drag by two-thirds (120 → 40)
- Each board runs as one Durable Object with SQLite storage. About 600 edits in 10 s become 10 row writes, and every 50 updates are compacted into a snapshot
- Owner, editor and viewer links are derived with SHA-256, enforced on the server, and the owner can revoke them live
- 217 unit tests and 35 multi-browser Playwright tests run in CI

### Querylite: SQL on your own files, entirely in the browser
**[Live demo](https://querylite.adamchebil.workers.dev)** · [Code](https://github.com/adamchebil33/querylite)
`TypeScript` `React` `DuckDB-WASM` `Apache Arrow` `Web Workers` `Cloudflare Workers AI`

Drop in a CSV, JSON, Parquet or Excel file and query it with SQL. No backend database, and your data never leaves the tab.

- DuckDB runs in a Web Worker. It loads 2.87M rows (18 MB Parquet) in 1.0 s, parses a 1M-row, 59 MB CSV in 0.5 s, and runs joins, aggregations and window functions over 2.87M rows in 18–137 ms (median)
- Results stream as Arrow batches into a virtualized table: 100,000 rows with fewer than 100 rows in the DOM. Exports always contain the full result
- An AI helper writes, explains and fixes SQL using only table and column names and types, never rows. Its output must parse as a single `SELECT` in DuckDB's own parser before it reaches the editor
- A Content-Security-Policy enforces the no-upload promise, and Playwright tests check that no data leaves the browser
- 75 unit tests and 49 end-to-end tests run in CI

### EduSpace: classroom platform built on microservices (team of 2)
[Code](https://github.com/AdamBhs/EduSpace)
`TypeScript` `Node.js` `Express` `PostgreSQL` `Prisma` `Redis` `RabbitMQ` `Socket.IO` `Elasticsearch` `Docker`

A Google Classroom–style platform with course material, auto-graded quizzes, grades, group chat, DMs, notifications and search.

- Wrote the API gateway (JWT checks, Redis rate limiting at 100 requests/min per IP, internal routes blocked) and 6 of the 7 services, which hold 81 of the 96 REST endpoints
- Built a RabbitMQ event bus with 12 event types and 5 consuming services, so deleting a classroom or creating a post triggers cleanup, search indexing and notifications
- Real-time chat runs on Socket.IO with the Redis adapter and Redis-backed presence, and I tested it across several instances. Notifications use SSE with Redis Pub/Sub
- Full-text search on Elasticsearch with typo tolerance, field boosting and highlighting, kept in sync by events

---

## Experience

**Software Engineering Intern, CraftSchoolship** · Remote (San Jose, CA) · Jun – Aug 2026

I was the sole engineer on a multi-tenant B2B employee-learning dashboard built with Python, Flask, Pydantic, SQLAlchemy, PostgreSQL, React and TypeScript. The code is private.

- Built 44 REST endpoints with capability-based access control (12 permissions, 4 role presets)
- Isolated tenants through one shared query helper, backed by 24 cross-company tests
- Sent email through a transactional outbox with retries and exponential backoff, plus an idempotent background scheduler
- Added AI learning-path suggestions through an async gateway, dropping made-up course IDs. Against a tag-matching baseline it scored 6.5/7 vs 4.0/7 on the cases where tags fail
- Ran 302 backend and 117 frontend tests in GitHub Actions, and cleared 37 Dependabot security advisories down to zero

---

## Tech I work with

| | |
|---|---|
| **Languages** | TypeScript, JavaScript, Python, SQL |
| **Frontend** | React, Vite, Tailwind CSS, TanStack Query, HTML Canvas |
| **Backend** | Node.js, Express, Flask, Cloudflare Workers & Durable Objects |
| **Data & messaging** | PostgreSQL, SQLite, Redis, RabbitMQ, Elasticsearch, DuckDB |
| **Real-time** | WebSockets, Socket.IO, Server-Sent Events, Yjs (CRDTs) |
| **Testing & DevOps** | Vitest, Playwright, pytest, GitHub Actions, Docker |

## Education

**Engineer's Degree, Software Engineering**, EPI International Multidisciplinary School, Sousse · 2024 – 2027 (expected)
