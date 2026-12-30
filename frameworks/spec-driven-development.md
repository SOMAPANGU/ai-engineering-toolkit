# AI-Assisted Specification-Driven Development

## Objective

Improve engineering quality and minimize AI-generated errors without introducing unnecessary process or token consumption.

## Workflow

### 1. Understand

- Clarify the problem and expected outcome.
- Investigate the current state.
- Establish facts using supporting evidence.

### 2. Design

- Evaluate appropriate solutions.
- Verify consequential technical assumptions.
- Agree on the proposed approach.

### 3. Specify

- Document the approved solution.
- Define implementation scope and constraints.
- Define measurable acceptance criteria.
- Establish functional validation methods.

### 4. Implement

- Follow the approved specification.
- Avoid unapproved design or scope changes.
- Raise unexpected findings before proceeding.

### 5. Verify

- Challenge the implementation independently.
- Validate outcomes against acceptance criteria.
- Collect evidence and disclose testing gaps.

### 6. Release

- Review deployment impact and rollback.
- Verify functionality after deployment.

## Quality gates

Before implementation:

- Do we understand and approve the solution?
- Are consequential technical assumptions verified?

Before PR approval:

- Does the implementation satisfy the specification?
- Is functionality demonstrated through evidence?

## Principles

- Specifications must be human-readable and AI-actionable.
- Successful deployment does not prove correctness.
- Scale effort according to complexity and risk.
- Automate repeatable validation wherever possible.
- Never conceal uncertainty or incomplete testing.

Use a separate verification session or model for high-risk changes. Verify evidence independently regardless of which model is used.
