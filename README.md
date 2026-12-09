# Constellation

**An open architecture for running AI agents and automated systems with clear human accountability.**

Most organizations feel stuck choosing between locking AI out of real work or taking on unacceptable risk. Static policy documents can't keep up with autonomous software, and handing permanent credentials to scripts and agents creates blind spots no leader can defend.

Constellation solves this with one simple shift: **treat accountability as a chain, not a checkbox.**

---

## The Core Idea: Two Axes of Accountability

In real organizations, accountability has never lived in a single cell on a chart—it has always moved along **two independent chains at once**:

1. **The Workflow Chain (Horizontal):** Who is accountable for completing *this specific task*—passing work along or subcontracting a step while remaining accountable for the outcome.
2. **The Stewardship Chain (Vertical):** Who is accountable for keeping *the capability itself* healthy, accurate, and governed over time—rolling up like an org chart from a system owner to executive leadership.

![Two Projections of the Same Graph — Horizontal Workflow vs. Vertical Stewardship](./two-axes-of-accountability.svg)

When accountability is modeled as an explicit chain instead of a static policy label, AI agents and automated services can participate as accountable intermediate links—under one strict rule: **every chain must terminate at a named human.**

---

## Core Principles

- **Two Primitives, One Model:** Everything is built from just `Entity` (a human, AI agent, script, or enterprise system) and `Contract` (an explicit, scoped agreement). One lightweight mechanism handles delegation, decision rights, access boundaries, and auditability together.
- **No Standing Keys:** Authority is granted for a specific contract and **expires when the work is done**—letting AI take real operational action without permanently handing over the keys to critical systems.
- **Comprehensible Human Ownership:** Every person at the end of a chain can see, in plain terms, what is operating under their name—and step in to approve, narrow, or suspend it.
- **Open & Vendor-Neutral:** Constellation defines the core rules, not a product stack. It works equally well for a small self-hosted setup or a large enterprise environment.

---

## What Does It Look Like in Practice?

### At Home — Helpful AI Without Handing Over Master Keys
- **Today:** You want an AI assistant to add groceries to a shared list, check a family calendar, or print a form. You either hand it full API tokens to your personal accounts (hoping a bad prompt doesn't delete your calendar or email your boss) or give up and copy-paste everything yourself.
- **With Constellation:** The assistant never holds your passwords or API keys. Narrow helper services handle the grocery list or printer under explicit contracts, anything outside the assistant's lane pauses for a one-tap approval on your phone, and you can see—or pause—everything running under your name in one place.

### In a Homelab or Dev Workflow — Guardrails Enforced by Architecture, Not Prompts
- **Today:** Coding and ops agents run on machines holding standing SSH keys and GitHub tokens. The only thing stopping an agent from pushing under the wrong account, publishing a private repo, or touching the wrong server is a prompt instruction—and double-checking it every time.
- **With Constellation:** Agents hold zero standing credentials. Thin service wrappers enforce exact repository, account, and visibility boundaries on every contract; elevated server access is time-bounded, requires a one-tap human sign-off, and vanishes automatically when the task ends.

### In the Enterprise — Real Operational AI With Built-In Control & Audit
- **Today:** Teams either lock AI into read-only chatbots while people burn days chasing approvals over email, or wire up brittle service accounts with permanent admin access and fragmented logs nobody can untangle during an audit.
- **With Constellation:** An operations agent can draft an urgent maintenance work-order invoice and move it toward payment—while Constellation enforces segregation of duties (the requester can never approve its own request), automatically escalates high-value spend to a named executive for a clear one-screen sign-off, executes the ERP update under a single-use grant that expires on completion, and hands auditors a complete, tamper-evident chain of custody.

---

## Status & Specification

Constellation is currently published as an open architecture specification (**`v0.1`**), with an updated specification, companion handbook, reference server (`constellationd`), and visual explorer in active development.

- **[`SPECIFICATION.md`](./SPECIFICATION.md)** — The Constellation Architecture Specification (`v0.1`).

---

## License

Licensed under the [Apache License 2.0](./LICENSE).
