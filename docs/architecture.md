# Architecture

End-to-end approval architecture using the enhancement pack.

```mermaid
flowchart TD
    A[Trigger<br/>item / form / manual] --> B[Compose Adaptive Card<br/>inject dynamic content]
    B --> C[Post card to Teams<br/>and wait for response]
    C --> D{Switch on action}
    D -->|approve| E[Update record + notify]
    D -->|approve_conditional| F[Apply conditions + notify]
    D -->|send_back| G[Return to requester]
    D -->|reject| H[Capture reason + notify]
    C -->|SLA timeout| I[Post escalation card<br/>to backup approver]
    I --> D
    E --> J[Log outcome<br/>list / Dataverse]
    F --> J
    G --> J
    H --> J
```

## Principles

1. **One card, one decision shape.** Pick the card that matches the decision —
   do not overload a single card with every possible action.
2. **Validate in the flow, not just the card.** Card JSON cannot express
   conditional validation or approval limits; the flow enforces business rules.
3. **Always log.** Every branch, including timeouts, writes an audit row.
4. **Govern before you ship.** DLP, environments, and least privilege are
   prerequisites, not afterthoughts.

## How this extends the base template

The widely-used base pattern is a single approve/reject card. This pack keeps
that backbone and adds the three decision shapes real processes need, plus the
governance to run them safely — demonstrating how to grow one asset into a
maintained pattern library.
