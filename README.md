# power-automate-adaptive-card-approval-enhancement-pack

An enhancement pack of **production-ready Adaptive Card patterns** for Power
Automate approval flows posted to Microsoft Teams. It extends the common
"approve / reject" card with three richer patterns — multi-option decisions,
input-collecting cards, and escalation/reminder cards — plus the flow design
notes and governance guardrails to run them safely.

> **Status:** v1.0.0 · MIT licensed · Card JSON, flow guidance, and templates
> only (no secrets, no client data).

## Problem statement

The default Power Automate approval card is fine for a yes/no decision and
nothing more. Real approval processes need to capture *why* a request was
rejected, route to a *specific* option, collect a *value* (an amount, a date, a
comment), and escalate when an approver goes quiet. Teams rebuild these from
scratch every time. This pack provides the cards and the flow patterns so you do
not have to.

## Audience

- Power Platform makers building approval flows
- Power Platform CoE teams standardizing approval patterns
- MSP and partner consultants delivering business-process automation
- Anyone extending an existing Teams approval flow beyond approve/reject

## What is included

| Path | What it is |
| --- | --- |
| `cards/01-approve-reject-with-reason.json` | Approve/reject card that requires a reason on reject |
| `cards/02-multi-option-decision.json` | A card with three+ routed decision actions |
| `cards/03-input-collection.json` | A card that collects structured input (amount, date, notes) |
| `cards/04-escalation-reminder.json` | A reminder/escalation card for stalled approvals |
| `cards/card-schema-notes.md` | Adaptive Card version notes and Teams rendering caveats |
| `flows/flow-patterns.md` | How to wire each card into a Power Automate flow |
| `flows/governance-guardrails.md` | DLP, environment, and error-handling guidance |
| `docs/architecture.md` | End-to-end approval architecture |
| `docs/examples.md` | Three worked approval scenarios |
| `docs/faq.md` | Common questions and pitfalls |
| `release-notes-v1.0.0.md` | What shipped in the first release |

## The four patterns

1. **Approve / reject with reason** — the baseline, improved: rejection requires
   a free-text reason so the requester gets actionable feedback.
2. **Multi-option decision** — replaces yes/no with three or more routed actions
   (e.g., Approve, Approve with conditions, Reject, Send back).
3. **Input collection** — the card gathers structured data (amount, date,
   comment) at decision time, so the flow can branch on real values.
4. **Escalation / reminder** — a follow-up card that fires when an approval
   stalls, optionally reassigning to a backup approver.

## Quick start

1. **Pick a card** from `cards/` that matches your decision shape.
2. **Read** `cards/card-schema-notes.md` for the Adaptive Card version and Teams
   rendering caveats.
3. **Wire it up** following the matching pattern in `flows/flow-patterns.md`
   (Post adaptive card and wait for a response → switch on the returned action).
4. **Apply the guardrails** in `flows/governance-guardrails.md` before promoting
   to a production environment.

## Repository structure

```
power-automate-adaptive-card-approval-enhancement-pack/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── .gitignore
├── release-notes-v1.0.0.md
├── cards/
│   ├── 01-approve-reject-with-reason.json
│   ├── 02-multi-option-decision.json
│   ├── 03-input-collection.json
│   ├── 04-escalation-reminder.json
│   └── card-schema-notes.md
├── flows/
│   ├── flow-patterns.md
│   └── governance-guardrails.md
├── docs/
│   ├── architecture.md
│   ├── examples.md
│   └── faq.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.md
    │   └── feature_request.md
    ├── PULL_REQUEST_TEMPLATE.md
    └── workflows/
        ├── link-check.yml
        └── link-check-config.json
```

## Limitations and assumptions

- Cards target **Adaptive Cards 1.5** as rendered in Microsoft Teams; some
  features render differently in other hosts. Validate in the Teams designer.
- Card JSON uses `[bracketed]` placeholders and `${dynamic}` tokens you replace
  with Power Automate dynamic content — they are templates, not live flows.
- Confirm connector and action availability against current Microsoft Learn docs.

## Roadmap / future enhancements

- A sequential multi-stage approval pattern (approver chain)
- A Dataverse-backed audit pattern for approval history
- A localized (French/English) card variant set

## MVP contribution relevance

This repository is a reusable, public artifact in the **Business Applications**
category. It extends an existing, already-published approval template into a
richer pack, modeling how to grow a single open-source asset into a maintained,
governed pattern library.
