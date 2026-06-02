# Flow-wiring patterns

How to wire each card into a Power Automate approval flow. All four follow the
same backbone: **compose the card → post and wait for a response → switch on the
returned `action` → act**.

## Backbone

1. **Trigger** — whatever starts the approval (a new item, a form submission, a
   manual trigger).
2. **Compose card** — build the card JSON, injecting dynamic content into the
   `${tokens}`.
3. **Post adaptive card and wait for a response** (Teams connector) — target the
   approver in a chat or channel.
4. **Switch** on `body('Post_adaptive_card...')?['data']?['action']`.
5. **Branch actions** — update the source record, notify the requester, log the
   outcome.

## Pattern 1 — Approve / reject with reason

- After the response, add a **Condition**: if `action` equals `reject` and
  `rejectReason` is empty, post a follow-up card asking for the reason (do not
  let an empty-reason rejection through).
- On `approve`: update status and notify the requester.
- On `reject`: write `rejectReason` back to the record and include it in the
  requester notification.

## Pattern 2 — Multi-option decision

- Use a **Switch** with one case per action (`approve`, `approve_conditional`,
  `send_back`, `reject`).
- `approve_conditional` and `send_back` should capture `decisionNote` and route
  the item differently (e.g., back to the requester vs. on to a second stage).

## Pattern 3 — Input collection

- Read the typed inputs from the response: `approvedAmount`, `effectiveDate`,
  `budgetCode`, `approverComment`.
- **Validate in the flow**: confirm `approvedAmount` is within the approver's
  limit; if not, route to escalation rather than committing.
- Write all captured values back to the source system for audit.

## Pattern 4 — Escalation / reminder

- Run the approval inside a **"Do until"** or use the wait action's timeout.
- If no response within the SLA (e.g., 24 hours), post the escalation card to a
  **backup approver** and mark the item escalated.
- On `escalate`, reassign and restart the wait targeting the backup.

## Idempotency and logging

- Write an outcome row (who, what, when, decision, note) to a list or Dataverse
  on **every** branch, including timeouts and escalations.
- Guard against double-processing if the flow re-runs by checking the record
  status before acting.
