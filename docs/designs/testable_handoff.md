# Testable design handoff

## Goals

An author can revise a feature by editing its intended behaviour and constraints.
The default handoff tells an implementer who needs the feature, which outcomes
matter and how to recognize success. The implementer can choose how to deliver
those outcomes against the checkout they actually have.

## Non-goals

Production coding, changes to EGM Lite and removal of the full review pipeline
are outside this change.

## User journeys and acceptance criteria

- An author brainstorming a feature gets independent feedback on the idea.
  The default brainstorm omits the implementation-readiness reviewer.
- Drafting captures user stories, observable acceptance examples and consequential
  design choices. A complete design can have no file inventory or work breakdown.
- An author reviewing a design can accept it after the feature review. This
  concludes the workflow and hands the document to the implementer.
- An implementer who explicitly requests a plan supplies the design to
  `egm-draft plan`. Planning uses the current checkout and produces a separate
  document suitable for the existing implementation-readiness review.

## Decisions

Reuse Draft's existing command with a plan argument so all skill-enabled hosts
can expose the same operation. Keeping the plan separate lets the implementer
refresh file-level choices without revising an accepted design. Existing combined
documents remain eligible for explicit full and implementation review.
