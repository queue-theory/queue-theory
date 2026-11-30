---
name: queue-theory-skill
description: Apply queueing theory to software-team work - kanban/WIP and lead time, customer-service responsiveness, message queues, and deployment pipelines - using the queue-theory guide's notation (lambda, mu, chi, rho, tau, omega, phi), utilization curve, Kingman's formula, Erlang C pooling, Little's Law, DORA metrics, and the overwork vicious cycle. Use when someone asks why waits explode near full utilization, how to size a team or a pool, how to reduce lead time, or what a symbol or rate in the guide means. This repo is a guide (Markdown plus a website), not a library. Not for maintaining the repo - see queue-theory-maintainer-skill.
---

# queue-theory-skill - using the queue theory guide

`queue-theory` is a **single guide** (`README.md`, translated under `locales/`)
and a website at <https://queue-theory.github.io/>. There is nothing to
install. It explains queueing theory for software development and gives a
consistent notation. In a checkout, read `README.md` (English) or
`locales/<code>/index.md`; use this file as a quick map.

## Core results (check exact definitions in README.md before quoting)

- **Utilization** rho = lambda / (c mu): fraction of time servers are busy. rho < 1 stable, rho = 1 unstable, rho > 1 the queue grows without bound.
- **Utilization curve** (M/M/1, S = average service time): lead time tau = S / (1 - rho); wait time omega = S rho / (1 - rho). At 50% utilization lead time is 2 S, at 80% 5 S, at 90% 10 S, at 95% 20 S, at 99% 100 S. So "keep everyone 100% busy" yields long lead times.
- **Kingman's formula** (VUT, G/G/1): omega ~ (rho/(1-rho)) x ((ca^2 + cs^2)/2) x S. Three levers: lower utilization (capacity, WIP limits), lower variability (smaller batches, uniform items, smoother arrivals), lower service time (automation).
- **Pooling and Erlang C**: one shared queue feeding c servers beats c separate queues (example in the guide: lead time 5 h versus about 2.8 h at 80% utilization). Erlang C gives P(wait) for M/M/c, used to staff to targets like "80% answered within 20 seconds". Pooling works best when any server can take any item.
- **Little's Law** and KPIs; **service metrics** (mean time to respond/repair/recover/resolve; DORA metrics).
- **Queue of queues**: Double Diamond and funnel models; **overwork vicious cycle**; **process flow** with behavior and variability parameters.
- **Seven insights** (Bob Wescott): plan lower peak utilization for slower service centers; the last 15% of anything is very hard to use; the closer to the edge the costlier a mistake; and more.
- **Kendall's notation** A/S/c/K/N/D for queue types (M/M/1, M/M/c, G/G/1).

## Notation (from the guide)

Counts: kappa (item count). Rates: lambda arrival, mu service, chi departure, delta done, alpha success, beta failure, sigma skip, epsilon error ratio (failure count / done count = beta / delta = beta / (alpha + beta)). Times: tau total (lead) time = omega wait + phi work (+ theta step time). The guide notes that textbook S = phi and mu = 1 / S. Five SVG diagrams of these live in `static/images/`.

## Common tasks

- *How many reviewers/agents do we need?* Estimate lambda (items/hour) and S, compute rho = lambda S / c, check the utilization curve and Erlang C; plan for rho well below 1 (the guide warns against planning for high utilization).
- *Why is lead time long though people work hard?* Check utilization near 90%+, high variability (large and small tickets mixed), and separate queues instead of a pool.
- *Choose WIP limits:* use Little's Law (WIP = throughput x lead time) from the Activity tracking section.
- *Explain a symbol:* look it up in "Queue theory notation" and "Service rate disambiguation".
- *Another language:* `locales/<language>-<region>/index.md` (e.g. `de-de`, `ja-jp`); formulas, code, and product names stay untranslated.

## Troubleshooting

- Symbols differ from textbooks (lambda/mu/rho match, but the guide adds chi, delta, alpha, beta, sigma); the intro of "Queue math" maps S to phi.
- The guide gives approximations and examples, not simulation tools; for exact multi-stage or non-stationary systems recommend modeling software.
- To change the guide, use `queue-theory-maintainer-skill`.
