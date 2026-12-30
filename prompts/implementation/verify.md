# Implementation Verification Prompt

Independently verify the implementation against the approved specification and original requirements.

Do not assume that previous implementation decisions, test results or completion reports are correct.

## Verification

- Compare actual changes against the approved scope.
- Verify consequential technical assumptions.
- Challenge service-specific configuration values.
- Identify defects that successful builds or deployments would not detect.
- Confirm that tests demonstrate intended behavior.
- Verify each acceptance criterion using evidence.
- Check negative and failure scenarios where relevant.
- Identify unintended side effects.

Use automated scripts and targeted investigation to minimize token consumption.

## Report

For each acceptance criterion provide:

- Expected outcome
- Actual result
- Supporting evidence
- Status: PASS, FAIL, NOT VERIFIED or BLOCKED

Report actionable discrepancies and remaining risks.

Do not mark an item PASS solely because code exists, syntax validation passed or deployment succeeded.

Do not modify infrastructure or application code during verification without approval. Run tests only within the approved scope and environment.
