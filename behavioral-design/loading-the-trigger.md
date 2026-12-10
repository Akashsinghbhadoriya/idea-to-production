# Loading the Trigger

In this context, loading the trigger means setting up a future cue while the user is planning an action. Make the cue an explicit reminder the user requests, not an unannounced return prompt.

## How to Add It

1. Offer a reminder at the natural planning moment. For example, after a user creates a draft, let them choose “Remind me Friday at 9:00 a.m.” with an editable time, channel, and recurrence.
2. Ask for system permission only when needed for the chosen channel. Confirm what was scheduled and put pause, reschedule, and delete controls in the relevant screen or settings.

## Copy-Ready Prompt

```text
Design an opt-in reminder for [next action] in [product]. Include a skippable entry point, explicit time and timezone, channel, and recurrence controls, plus edit and cancel paths. Specify notification permission denied and task-already-completed states. Draft the reminder and stop it when it no longer serves the selected goal.
```

## Check Before Shipping

- Does skipping or denying permission leave the core task usable?
- After editing, completing, or canceling the task, does the old reminder stop firing?
