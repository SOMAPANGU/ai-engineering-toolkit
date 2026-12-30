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

## Reporting Requirements

- Perform a thorough technical review, but keep the response concise and human-readable.
- Use simple English and avoid unnecessary technical jargon.
- Start with an overall verdict: READY, NEEDS CHANGES, or BLOCKED.
- Summarize findings in a table with the following columns: Priority, Problem, Why It Matters, Recommended Action.
- Limit each finding to one short row.
- Separate confirmed defects from unverified concerns.
- Group related findings and avoid repetition.
- Retain detailed supporting evidence and technical references, but present them separately when requested or necessary to substantiate a finding.
- Clearly identify blockers and decisions required from me.
- End with a concise recommendation on how to proceed.
- Aim for a summary that can be understood within 60 seconds, without concealing material risks.

The objective is to maintain thorough technical investigation while minimizing the cognitive load on the human reviewer.

Do not modify code or silently change the specification. Avoid stylistic feedback that does not improve correctness.
