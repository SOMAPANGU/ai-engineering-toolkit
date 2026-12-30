# Specification Review Prompt

Independently challenge the proposed specification before implementation.

Review for:

- Misunderstood or missing requirements.
- Incorrect current-state assumptions.
- Unverified technical claims or configuration values.
- Unsupported service capabilities.
- Ambiguous implementation instructions.
- Missing dependencies or integration considerations.
- Security, reliability and compatibility risks.
- Acceptance criteria that do not prove functionality.
- Tests that could pass even if the solution is incorrect.

Verify consequential claims using authoritative documentation or observable evidence.

Report only actionable findings.

For each finding provide:

- Severity
- Issue
- Supporting evidence
- Recommended correction

Distinguish confirmed issues from unverified concerns.

Do not modify code or silently change the specification. Avoid stylistic feedback that does not improve correctness.
