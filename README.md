# go-notebook

Go learning notebook by **Achmad Nabil** — Senior Backend Engineer extending into Go after ~5 years on Node.js (payments, multi-tenant ERP, distributed systems for European enterprise clients).

This repo is a working notebook: exercises, experiments, and notes as I work through the language. Production-grade Go projects will live in separate dedicated repos once I start building them.

---

## Why Go

After 5 years primarily on Node.js + TypeScript, I'm picking up Go for:

- **Concurrency model** — goroutines and channels for backend work where Node's event loop becomes a constraint
- **Single-binary deployment** — operational simplicity vs. Node's `node_modules` ecosystem
- **Strong typing without TypeScript overhead** — compiled, fast, opinionated
- **Job market fit** — Go is heavily used in the payments, fintech, and infrastructure roles I'm targeting next

## How I'm learning

Output-based, not hour-based. Weekly milestones I can demo by Sunday, not daily streaks for the sake of streaks.

Reading list:
- [A Tour of Go](https://go.dev/tour/) — interactive, official
- [Effective Go](https://go.dev/doc/effective_go) — style and idioms
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments) — what reviewers will flag
- [Practical Go (Dave Cheney)](https://dave.cheney.net/practical-go/presentations/qcon-china.html) — real-world advice

## Repo structure

Each folder corresponds to a topic or week. Each folder has its own `README.md` with notes on what I learned and what tripped me up.

```
go-notebook/
├── week-01-tour-and-http/
├── week-02-json-and-postgres/
├── week-03-concurrency/
├── week-04-http-middleware/
├── week-05-testing/
└── ...
```

## Progress

- [ ] **Week 1** — Tour of Go, basic HTTP server returning JSON
- [ ] **Week 2** — JSON encoding/decoding, Postgres connection with `database/sql`
- [ ] **Week 3** — Concurrency: goroutines, channels, `context.Context` cancellation
- [ ] **Week 4** — HTTP middleware, error handling patterns, structured logging
- [ ] **Week 5** — Testing patterns, table-driven tests, benchmarks
- [ ] **Week 6** — First real project graduates to its own repo

## What this repo is not

- **Not a tutorial** — these are my working notes, not a teaching resource. If you want to learn Go, the official docs above are better starting points.
- **Not production-grade code** — exercises are intentionally rough. Polished work lives in project repos.
- **Not a daily streak** — I push when there's something worth pushing. Quality over commit count.

## Background

I spent ~5 years at [Zettabyte](https://www.linkedin.com/in/eldruzo) building backend systems for European enterprise clients — Stripe and Adyen integrations, multi-tenant ERP at 60K+ users, near-zero finance incidents through disciplined incident response and idempotent webhook processing. Now job-hunting for senior backend / fullstack remote roles while extending my stack.

- **LinkedIn:** [linkedin.com/in/eldruzo](https://linkedin.com/in/eldruzo)
- **GitHub:** [github.com/eldruzo](https://github.com/eldruzo)
- **Email:** nabileldruzo@gmail.com

---

*Started May 2026. Updated as the notebook grows.*