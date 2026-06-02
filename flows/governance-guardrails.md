# Governance guardrails

Before promoting any of these patterns to production, apply these guardrails.
They reflect standard Power Platform governance practice.

## Environments

- Build and test in a **development** environment; promote to **production**
  through a managed solution, not by editing live flows.
- Restrict production environment creation to the CoE (see the companion
  governance decision register repo).

## Data loss prevention (DLP)

- Confirm the Teams and data connectors used are in the **same DLP group** for
  the target environment, or the flow will fail to run.
- Do not combine a business-data connector with a non-business connector in the
  same flow unless your DLP policy explicitly allows it.

## Least privilege

- Run the flow under a **service account** or appropriate connection owner, not
  a personal account that may be deprovisioned.
- Grant the flow only the connections it needs.

## Error handling

- Add **Configure run after** on critical actions to catch failures and notify a
  monitoring channel.
- On any unhandled failure, ensure the source record is left in a recoverable
  state (not half-approved).

## Auditability

- Log every decision (approve, reject, conditional, send-back, escalate,
  timeout) with actor and timestamp.
- Keep approver comments and rejection reasons for the retention period your
  policy requires.

## Solution hygiene

- Package cards and flows as a **managed solution** with a version number.
- Use environment variables for channel IDs, approver groups, and SLA durations
  instead of hard-coding them.
- Document the approval logic in the source record or a wiki so it survives
  maker turnover.
