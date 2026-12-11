# BAION Systems LLC

BAION builds coordination software for AI agents and software services. The coordination substrate is an active research program: agents couple through a shared dynamical medium instead of waiting on a central orchestrator, and we are testing whether that coupling can support consensus, task allocation, and recovery from disruption — claims bounded by what named runs prove. A public research result is the [synchronization-resistance study](https://github.com/BaionSyS/synchronization-resistance), which measures how hard it is to get independent LLMs to agree.

For the synchronization study, we publish the measurements, checksums and scorecard analysis. The engine that produced the measurements remains private.

Where a named BAION instrument gives an answer, the receipt is documented with that instrument: the [receipted Scheduler run](https://demo.baion.dev) replays a week you have already lived so you can check the method against your own records, and [baion-std](https://github.com/BaionSyS/baion-std) ships a one-command cross-lineage verifier. Records from private evaluation runs stay with the evaluation package described below and are shared under NDA.

A veteran-owned small business in Raleigh, North Carolina; service-disabled veteran-owned (self-certified; SBA certification in progress). Founder-led and local-first. Registration and certification status: [baion.dev/entity](https://baion.dev/entity).

## What's public here

- [`baion-std`](https://github.com/BaionSyS/baion-std) — seven languages producing byte-identical canonical JSON + SHA-256 over the tested corpus, checked by a one-command cross-lineage verifier. [CI](https://github.com/BaionSyS/baion-std/actions/workflows/verify.yml) re-runs the verifier on every push to `main` and every pull request (tested agreement on the covered inputs, not a proof of canonicalization correctness against an independent oracle).
- [`baion-vault-method`](https://github.com/BaionSyS/baion-vault-method) — the governance method behind the work: receipts establish state, exact-byte review and promotion, positive controls before negative results, preserved retractions — as a reference methodology with executable enforcement, not just documentation.
- [`synchronization-resistance`](https://github.com/BaionSyS/synchronization-resistance) — a pre-registered study measuring how hard it is to get independent LLMs to agree. Three hypotheses passed, one was inconclusive, one failed — all reported. Pre-registration and archival DOI linked from the repo; not peer reviewed.
- [`framework`](https://github.com/BaionSyS/framework) — essays on multi-model consensus, accountability, and why convergence is the product. Historical material from early 2026; later work bounds some of its claims, and the repo carries editor's notes saying where.
- More at [baion.dev](https://baion.dev) — instruments, evidence (DOI, pre-registration, federal filings), and method.
- **Live demo:** [demo.baion.dev](https://demo.baion.dev) — BAION Scheduler: a personal scheduling beta and labeled practice examples, with calendar-export and anonymous-receipt controls.
- **[TimeCairn](https://timecairn.com)** — the inventor registry in public preview, with timestamped evidence records and downloadable proof material.

## Private evaluation work

The current private evaluation package is available by invitation after a
mutual NDA. It includes runnable examples, contract tests, architecture notes,
and reproducibility receipts. It is an evaluation surface, not a published
benchmark result or a finished benchmark integration.

The underlying mechanisms are described across U.S. Provisional Patent
Applications #64/042,046 (filed April 17, 2026), #64/143,042 (filed August 28,
2026), #64/145,679 (filed September 1, 2026), and #64/174,601 (filed October
12, 2026). These are provisional applications; no patent grant is asserted.
[baion.dev/evidence](https://baion.dev/evidence) is the canonical source of
current filings and federal disclosures. The engine source and full internal
harness remain unreleased pending counsel review. BAION's long-run model is
open: the business charges for responsibility, not control.

## Contact

Steven A. Mullins Jr., Founder / Managing Member — [steven.mullinsjr@baion.dev](mailto:steven.mullinsjr@baion.dev). Company contact and registration: [baion.dev/entity](https://baion.dev/entity).

© BAION Systems LLC. This profile text is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
