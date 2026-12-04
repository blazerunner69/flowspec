# FlowSpec — Project direction

## The problem I want to explore

A design handoff often communicates the expected path through a product very clearly. The less common paths can be harder to spot: a request fails, a payment takes longer than expected, a list is empty, a user repeats an action, or a person needs to recover after an interruption.

These scenarios are not always missing because someone overlooked UX fundamentals. They can be difficult to track across many screens, flows and states, especially when a team is moving quickly.

FlowSpec is an exploration of whether a focused review tool can help make these gaps more visible.

## Who it may help

The initial audience is:

- independent product and UX designers;
- small product teams without a dedicated UX review function;
- developers who need clearer interaction requirements before implementation.

These are intended audiences, not current users or confirmed demand.

## Product direction

FlowSpec should review journeys, not judge visual taste. Its job is to help someone ask better questions about completeness and behaviour.

A useful finding should answer:

1. What part of the journey is being discussed?
2. What scenario or transition might be missing or unclear?
3. Why could it matter to the user?
4. What could the team consider doing next?
5. What evidence supports the observation?

## Example review scenario

Consider a checkout journey with these steps:

- review order;
- submit payment;
- payment success.

A reviewer might ask:

- Is there a visible loading state after submission?
- What happens if the payment provider takes time to respond?
- Can the user accidentally submit twice?
- Is there a clear failure and retry path?
- What happens if the user leaves and returns before confirmation?

These questions illustrate the intended review style. They are not results from a functioning FlowSpec analyser.

## Scope boundaries

FlowSpec is not intended to:

- automatically decide whether a design is good or bad;
- replace user research or usability testing;
- guarantee accessibility or legal compliance;
- invent missing product requirements;
- send private design files to an AI service without clear user awareness and consent.

## First milestone

The first milestone is a small, testable flow-review core:

- a documented input format for screens and transitions;
- a handful of deterministic checks;
- example input journeys;
- expected findings for each example;
- clear explanations and limitations.

Only after this foundation is understandable and testable should AI-assisted interpretation be added.

## Open questions

- What is the simplest useful representation of a user flow?
- Which checks can be deterministic, and which require human judgement?
- What is the best first integration point: a standalone prototype or Figma?
- How can design context be handled without collecting more data than necessary?
- How should findings link back to the exact frame or transition?

The answers should come from small experiments and feedback, not assumptions.
