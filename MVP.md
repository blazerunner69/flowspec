# First milestone: a testable flow-review core

This document defines a proposed first milestone. It is a plan, not a claim that these capabilities exist today.

## Goal

Given a small description of a user journey, identify a few specific interaction scenarios worth reviewing and explain why they matter.

## In scope

### 1. A simple flow format

Represent a journey as:

- screens or states;
- actions available in each state;
- transitions caused by those actions;
- terminal or recovery states.

The first format can be plain JSON so it is easy to inspect, version and test.

### 2. A small set of checks

Start with a limited set of explainable checks, for example:

- an action points to a state that does not exist;
- a non-terminal state has no outgoing transition;
- a form submission path has no described pending state;
- a failure state has no described retry or recovery path.

Not every flow needs every state. A check should flag something for review, not assume the product requirement.

### 3. Findings with context

Each finding should include:

- a stable rule identifier;
- the screen or transition involved;
- a concise explanation;
- why it may matter;
- a suggested question or next step;
- a confidence or review-needed marker.

### 4. Test examples

Every rule should have:

- a small input example;
- the expected finding;
- a case where the rule should not trigger;
- an explanation of known limitations.

## Out of scope for the first milestone

- a published Figma plugin;
- automatic access to private Figma files;
- AI-generated redesigns;
- claims of full WCAG compliance;
- team accounts or cloud storage;
- analytics or user tracking.

## Acceptance criteria

The milestone is ready for review when:

- the input format is documented;
- the example journeys can be parsed;
- each implemented rule has tests;
- results identify the relevant screen or transition;
- false positives and limitations are documented;
- a new contributor can run the examples by following the README.

## Next decision

Choose the first implementation language and project structure after validating the input format and test examples.
