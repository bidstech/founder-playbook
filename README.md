# Founder Playbook

This repository contains the evolving thesis, evidence, decisions, and operating principles behind the company.

It is not a product repository.

It is the company's thinking system.

The purpose of this repository is to ensure that the company is built from evidence, not assumptions; from real operational problems, not feature ideas; and from deliberate decisions, not momentum.

---

## Core Belief

> Every business evolves.
> Their software should evolve with them.

Businesses constantly change because of growth, regulation, competition, customer behavior, organizational changes, and operational complexity.

Software often fails to keep pace.

The gap between business change and software adaptation creates what we currently call:

## Software Lag

Software Lag is the delay between a change in the business and the ability of its systems to support that change.

Our long-term ambition is to reduce that gap.

---

## Why This Repository Exists

This repository exists to document:

* What we believe
* Why we believe it
* What evidence supports it
* What evidence challenges it
* What we still do not know
* Which decisions we have made
* Why those decisions were made
* How our thinking changes over time

The goal is not to preserve old ideas.

The goal is to make changes in our thinking visible, traceable, and evidence-based.

---

## Operating Principles

### 1. No decision without evidence

Major product and company decisions should be supported by customer evidence, operational observations, market research, or validated patterns.

### 2. No coding without a thesis

We do not build features simply because they sound useful.

Every meaningful product initiative should connect to a documented problem, hypothesis, or pattern.

### 3. No feature without observed pain

Customer requests are inputs, not instructions.

We look for the underlying operational problem before deciding what to build.

### 4. No roadmap without patterns

One interview can reveal a story.

Repeated evidence reveals a pattern.

Only patterns should materially influence the roadmap.

### 5. Counter-evidence is valuable

Evidence that weakens our thesis is not a threat.

It helps us identify where the thesis is wrong, incomplete, or only applicable to certain businesses.

---

## Current Founder Thesis

Our current thesis is:

> Businesses change faster than traditional software can adapt.

As businesses evolve, their teams compensate through spreadsheets, WhatsApp, manual processes, duplicated data entry, custom development, and dependency on vendors or internal developers.

We believe businesses need systems that can evolve with their operations without forcing the business to conform to rigid software.

This thesis is provisional.

It must be tested and refined through direct customer discovery.

Read the current thesis:

* [`THESIS.md`](./THESIS.md)

---

## Current Research Direction

We are currently focused on Indonesian small and mid-market businesses with meaningful operational complexity, especially:

* Multi-branch businesses
* F&B chains
* Retail businesses
* Service businesses
* Distribution businesses
* Businesses with changing SOPs, approvals, roles, and reporting needs

We are not assuming that all UMKM are part of the target market.

The current priority is to identify businesses where operational change creates measurable cost, delay, or dependency.

---

## Research Questions

The most important questions currently being investigated are:

1. How frequently do business operations change?
2. What usually triggers those changes?
3. What happens when existing software cannot support them?
4. Which workarounds are created outside the main system?
5. How much time, money, and decision delay do those workarounds create?
6. Who is responsible for adapting the system?
7. How long does system adaptation take?
8. Are businesses willing to pay for adaptability?
9. Do business owners want to change systems themselves?
10. Or do they want someone else to change the system faster and more affordably?

---

## Repository Structure

```text
founder-playbook/
├── README.md
├── MANIFESTO.md
├── THESIS.md
├── ROADMAP.md
│
├── research/
│   ├── secondary/
│   ├── interviews/
│   ├── patterns/
│   ├── counter-evidence/
│   └── backlog/
│
├── evidence/
│   ├── regulations/
│   ├── articles/
│   ├── customer-quotes/
│   └── screenshots/
│
├── decisions/
├── templates/
└── journal/
```

---

## How Knowledge Flows

The expected flow is:

```text
Observation
    ↓
Evidence
    ↓
Interview Insight
    ↓
Repeated Pattern
    ↓
Hypothesis Update
    ↓
Decision
    ↓
Product Direction
```

Raw observations should not immediately become product features.

They must first be interpreted, compared, challenged, and connected to broader patterns.

---

## Directory Guide

### `/research/secondary`

External research, reports, regulations, academic studies, market observations, and industry analysis.

### `/research/interviews`

Customer and stakeholder interview notes.

Each interview should focus on actual events, behavior, timelines, workarounds, and consequences.

### `/research/patterns`

Patterns that appear repeatedly across interviews or evidence sources.

A pattern should include supporting evidence, counter-evidence, confidence level, and strategic implications.

### `/research/counter-evidence`

Evidence that weakens or contradicts the current thesis.

This folder is intentionally separate to prevent confirmation bias.

### `/research/backlog`

Questions and hypotheses that require further investigation.

### `/evidence`

Primary or supporting materials used in research and decisions.

Examples include regulations, customer quotes, screenshots, reports, and source references.

### `/decisions`

Important strategic and product decisions.

Each decision should document:

* Context
* Evidence
* Alternatives considered
* Risks
* Decision
* Expected consequences
* Review date

### `/templates`

Reusable formats for interviews, evidence, patterns, and decisions.

### `/journal`

Founder reflections, changing convictions, unresolved tensions, and lessons learned.

The journal is not a decision record.

It is a place to make founder thinking visible before it becomes formal company direction.

---

## Current Phase

We are currently in:

## Phase 1 — Discovery Preparation

The immediate objective is to build a reliable learning system before beginning large-scale product development.

Current priorities:

* Finalize the founder thesis
* Prepare interview templates
* Conduct 30–50 customer interviews
* Identify repeated operational change patterns
* Quantify Software Lag
* Collect counter-evidence
* Determine the first product wedge

---

## Definition of Progress

Progress is not measured by:

* Number of features imagined
* Number of screens designed
* Number of lines of code written
* Number of tools evaluated

Progress is measured by:

* Quality of evidence collected
* Number of assumptions invalidated
* Clarity of repeated patterns
* Strength of the company thesis
* Quality of strategic decisions
* Confidence in the first wedge

---

## What This Repository Is Not

This repository is not:

* A product backlog
* A feature request list
* A pitch deck
* A business plan
* A marketing repository
* A replacement for the source code repository
* A place to defend founder opinions

It is a system for learning how the company should be built.

---

## Start Here

Recommended reading order:

1. [`MANIFESTO.md`](./MANIFESTO.md)
2. [`THESIS.md`](./THESIS.md)
3. [`research/secondary/`](./research/secondary/)
4. [`ROADMAP.md`](./ROADMAP.md)
5. [`decisions/`](./decisions/)
6. [`research/patterns/`](./research/patterns/)

---

## Repository Status

```text
Status: Early discovery
Thesis version: v0.2
Product status: Not yet defined
Wedge status: Unknown
Primary focus: Learning
```

---

## Closing Principle

> We are not trying to move fast by building quickly.

> We are trying to move fast by reducing the number of wrong things we build.
