# Initial UX review catalogue

This is a working catalogue of questions FlowSpec may eventually help surface. It is not a validated UX standard, and the presence or absence of a state is not automatically a defect.

Each check needs a clear scope, evidence and documented limitations before it becomes an implemented rule.

## Flow structure

### FLOW-001 — Unresolved transition
Does an action point to a screen or state that is not present in the supplied flow?

**Why review it:** The interaction may lead to an undefined destination or the flow description may be incomplete.

### FLOW-002 — Possible dead end
Does a non-terminal state have no outgoing transition?

**Why review it:** A user may be unable to continue or recover. Some states are intentionally terminal, so the rule needs an explicit way to mark them.

## Waiting and processing

### STATE-001 — Submission without a pending state
Does a submission action have no described waiting or pending behaviour?

**Why review it:** Users may not know whether the action was received, and may repeat it.

### STATE-002 — Long-running operation without a timeout path
Is there no described outcome for an operation that takes unusually long?

**Why review it:** Users may need guidance when a response is delayed or never arrives.

## Failure and recovery

### RECOVERY-001 — Failure without a next step
Does a failure state provide no described recovery action or explanation?

**Why review it:** Users may be left unsure how to continue.

### RECOVERY-002 — Retry may repeat a consequential action
Could retrying an action create a duplicate submission or transaction?

**Why review it:** Retrying should be safe or clearly explain the possible outcome.

## Empty and first-use experiences

### EMPTY-001 — Empty state not described
Does a data-dependent screen have no documented empty-state behaviour?

**Why review it:** A blank area may not explain what happened or what the user can do next.

### EMPTY-002 — First-use path not described
Does a feature have no documented behaviour before the user has created or added anything?

**Why review it:** New users may need context or a clear first action.

## Important caveats

- A flow diagram may omit implementation details that exist elsewhere.
- Some products intentionally prevent retries or provide no recovery within the current journey.
- A rule may not understand business-specific constraints.
- Accessibility requires more than checking a flow graph.
- AI-generated suggestions can be wrong or overly generic.

Findings should be phrased as review prompts unless the tool has enough evidence for a deterministic structural issue.
