# AI Answerability Diagnostic — anonymized sample

**An anonymized walkthrough of the diagnostic method and what a report contains.**

This repository mirrors, in the open, the method behind the [AI Answerability Diagnostic](https://answerability.ai) — a written intelligence report on how AI search systems (ChatGPT, Claude, Gemini, Perplexity, Grok) retrieve, trust, and cite a company across buyer-intent queries. It is published so a prospective client, a partner, or a journalist can see exactly how a finding is produced before commissioning one.

Everything here is **illustrative or anonymized**. No client data appears in this repository. Real engagements are confidential under MNDA. The exhibits are the same sanitized figures published on [answerability.ai](https://answerability.ai); the firm names that appear in capture examples are public companies observed in real cross-engine captures and are used to illustrate category dynamics, not as clients.

---

## What a diagnostic is

A buyer asks an AI engine to recommend a provider. Some companies get named; most do not. The diagnostic answers three questions for a specific company in a specific category:

1. **Where do you stand** across five engines, today, for the questions your buyers actually ask?
2. **Why** — which of the three pillars (Content, Retrieval, Trust) is the binding constraint on each page that matters?
3. **What to do, in what order** — a sequenced roadmap ranked by expected lift against effort, re-measured at day 90.

The output is a written dossier, not a dashboard. The full conceptual framework is documented at [answerability/answerability-framework](https://github.com/answerability/answerability-framework); the full versioned protocol is at [answerability.ai/methodology](https://answerability.ai/methodology/).

---

## The method, in five steps

| Step | What happens |
|---|---|
| **1. Prompt set** | ~60 buyer-intent prompts built from 4–6 buyer archetypes, across decision stages (awareness, comparison, risk, pricing, fit, post-purchase). No keyword tools. |
| **2. Capture** | Each prompt issued to five engines through web-grounded interfaces within a 21-day window — ≈300 observations. Cited URLs, named competitors, sponsor presence/absence, and full answer text recorded verbatim. |
| **3. Scoring** | Every cited URL scored 0–100 on Content, Retrieval, and Trust, rolled into a composite Answerability score governed by the weakest pillar. |
| **4. Report** | A written dossier: executive finding, per-engine citation landscape, URL-level scores, scoped work orders, a sequenced 30-day roadmap. |
| **5. Re-audit** | At day 90, the *same* prompt set is re-run and the delta reported per pillar and per engine. |

See [`METHODOLOGY.md`](METHODOLOGY.md) for the detailed walkthrough.

---

## What the report contains

A diagnostic dossier is organized as follows:

1. **Executive finding** — the one-paragraph answer to "where do we stand and why," with the single highest-leverage move.
2. **Per-engine citation landscape** — for each of the five engines: which prompts surfaced you, which surfaced competitors, and the source mix the engine drew on. Scored per engine because engines diverge.
3. **Competitor citation map** — who gets named where, and on what basis (own content vs. third-party listicle vs. entity-graph presence).
4. **URL-level scoring** — up to 50 cited URLs scored across the three pillars, each tagged with its binding constraint.
5. **Scoped work orders** — concrete, page-level instructions ranked by expected lift against effort.
6. **30-day roadmap** — the work orders sequenced into a plan.
7. **Stated limitations** — what the reading does and does not claim.

---

## Exhibits

These are illustrative figures from the published sample. Each is anonymized or synthetic.

### Composite summary
The headline reading: the composite Answerability score and how the three pillars contribute, with the binding constraint identified.

![Composite Answerability summary](exhibits/summary.png)

### Per-engine citation matrix
The same prompts produce different cited sets across engines. This matrix shows where a company is named and where competitors are, engine by engine — the divergence that makes per-engine scoring necessary.

![Per-engine citation matrix](exhibits/enginematrix.png)

### The Trust gap
The most common real pattern: strong Content, strong Retrieval, weak Trust. The page is well-written and crawlable, but the wider web does not corroborate the source, so engines read it and cite someone else.

![Trust gap exhibit](exhibits/trustgap.png)

---

## What this sample is not

- **Not a real client report.** Engagement deliverables are confidential. This shows the *shape* of the work, not any client's data.
- **Not a guarantee.** The method predicts and prioritizes; it does not promise a citation.
- **Not stationary.** Engine behavior changes; every engagement includes a day-90 re-audit for that reason.

---

*Maintained by [Answerability](https://answerability.ai). Released under [CC BY 4.0](LICENSE). To commission a diagnostic for your company, see [answerability.ai/order](https://answerability.ai/order). Corrections welcome via issues.*
