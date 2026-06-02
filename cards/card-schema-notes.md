# Adaptive Card schema and Teams rendering notes

## Target version

All cards target **Adaptive Cards schema 1.5**, which Microsoft Teams supports.
Set `version` to `"1.5"` and validate in the [Adaptive Cards designer]
(https://adaptivecards.io/designer/) with the Teams host selected.

## Tokens and placeholders

- `${dynamicContent}` tokens are meant to be replaced by Power Automate dynamic
  content when you compose the card body. If you use the native templating
  language, bind these via the data payload; otherwise replace them inline in a
  Compose action.
- `[bracketed]` text in docs marks where you supply your own values.

## Teams rendering caveats

- **Action.Submit** is the action type that returns data to a "Post adaptive
  card and wait for a response" action. Avoid `Action.Http` for approval
  round-trips.
- **Input validation**: Teams enforces `isRequired` on inputs at submit time for
  1.3+ cards. For the reason-on-reject pattern, enforce the "reason required
  only on reject" rule in the flow (see flow patterns) because conditional
  per-action validation is not expressed in card JSON alone.
- **Container styles** (`warning`, `good`, `attention`) render as colored
  accents in Teams — used here for the escalation card.
- **Input.Date / Input.Number** render as native pickers in Teams desktop and
  mobile; always handle empty values in the flow.
- Keep cards **short**. Long cards are truncated with a "see more" in some Teams
  surfaces; put the decision actions where they are always visible.

## Accessibility

- Provide a `label` on every input (done in these cards) so screen readers
  announce the field purpose.
- Do not rely on color alone to convey meaning — the action titles carry the
  meaning, the styles only reinforce it.
