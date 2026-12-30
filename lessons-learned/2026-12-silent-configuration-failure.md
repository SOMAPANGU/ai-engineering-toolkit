# Silent Configuration Failures

## Incident

An infrastructure monitoring resource was deployed successfully using an incorrect service-specific metric name.

The configuration passed syntax validation, deployment and code review but did not perform its intended function.

## Contributing factors

- Technical assumptions were not independently verified.
- The specification omitted important configuration details.
- Acceptance criteria focused on resource existence.
- Validation did not demonstrate actual behavior.
- Missing metric data resulted in a misleading healthy state.

## Lessons

- Syntactically valid configuration can be functionally wrong.
- Successful deployment does not prove functionality.
- Documentation and runbooks can repeat an incorrect assumption and create false confidence.
- Consequential service-specific configuration must be verified.
- Acceptance criteria must describe observable outcomes.

## Process improvements

- Verify consequential technical assumptions during design.
- Review specifications before implementation.
- Define functional validation with expected results.
- Independently verify implementations before approval.
- Automate repeatable validation where possible.
