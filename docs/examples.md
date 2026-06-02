# Worked examples

## Example 1 — Expense approval with reason on reject

- **Card:** `01-approve-reject-with-reason.json`.
- **Flow:** on reject with an empty reason, re-prompt; on approve, update the
  expense record and notify finance; on reject, write the reason back and notify
  the requester.
- **Outcome:** requesters always learn *why* something was rejected.

## Example 2 — Vendor request with conditional approval

- **Card:** `02-multi-option-decision.json`.
- **Flow:** `approve_conditional` captures the approver's note and routes the
  request to a procurement review stage; `send_back` returns it to the requester
  with the note.
- **Outcome:** the process handles the messy middle, not just yes/no.

## Example 3 — Purchase approval that sets terms

- **Card:** `03-input-collection.json`.
- **Flow:** captures approved amount, effective date, and budget code; the flow
  checks the amount against the approver's limit and escalates if it exceeds it.
- **Outcome:** the decision and its terms are captured in one step and audited.

## Example 4 — Stalled approval escalation

- **Card:** `04-escalation-reminder.json`.
- **Flow:** after a 24-hour SLA with no response, the escalation card posts to a
  backup approver and the item is marked escalated.
- **Outcome:** approvals no longer die in a busy approver's chat.
