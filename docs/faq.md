# FAQ

**Q: Are these live flows I can import?**
No — they are **card templates plus flow patterns**. The card JSON uses
placeholders and tokens you bind to your own Power Automate dynamic content. The
patterns tell you exactly how to wire them.

**Q: Why enforce the reject reason in the flow instead of the card?**
Adaptive Card JSON cannot express "this input is required only when a specific
action is chosen." The flow checks for an empty reason on reject and re-prompts.

**Q: Which Adaptive Card version do these target?**
1.5, as rendered in Microsoft Teams. Validate in the Adaptive Cards designer
with the Teams host selected.

**Q: Do I need premium Power Automate licensing?**
The Teams approval and adaptive-card actions have specific licensing and
connector requirements that change over time — confirm on Microsoft Learn for
your plan.

**Q: How do I keep channel IDs and approver groups out of the flow?**
Use environment variables, set per environment, instead of hard-coding. See
`flows/governance-guardrails.md`.

**Q: Can I add a multi-stage approver chain?**
That sequential pattern is on the roadmap. For now, chain two waits with a
switch between them.
