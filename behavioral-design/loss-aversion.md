# Loss Aversion

People can weigh a potential loss more heavily than a comparable gain. The strength of that effect varies by context; don't assume a fixed multiplier.

## How to Add It

1. Name what actually changes before an irreversible action. For example, say “Delete this draft and its unsaved edits?” rather than “Lose all your hard work?”
2. Offer a practical way to prevent the loss, such as saving a copy, exporting, or recovering from trash. Don't add a confirmation to an ordinary, reversible action that already has Undo.

## Copy-Ready Prompt

```text
Review [action] in [product]. Identify exactly what the user could lose, what remains, and what can be recovered. Propose the least disruptive design: inline warning, confirmation, or Undo. Draft neutral button labels and copy for success, failed recovery, and any retention deadline. Exclude guilt and exaggerated consequences. Return the flow and acceptance criteria before implementing.
```

## Check Before Shipping

- Can users explain what is lost versus retained before committing?
- If the UI promises Undo or recovery, does it work for the full stated window?
