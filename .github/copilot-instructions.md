# Copilot repository instructions

## Source of truth

- Treat `docs/solution-brief.md` as the source of truth for the demonstration's business objectives, architecture, data contracts, financial assumptions, controls, acceptance criteria, and unresolved decisions.
- Treat README.md as a high-level entry point, not as the authority for detailed requirements.
- When behavior changes, update the solution brief and any directly related documentation in the same review.

## Change style

- Make small, focused, reviewable changes.
- Do not implement an entire solution in an unrelated documentation or code change.
- Preserve existing intent and avoid introducing new product capabilities or deployment steps without approved requirements.

## Synthetic-data and determinism requirements

- Preserve deterministic generation with a fixed seed.
- Preserve synthetic/demo-only labels for data, entities, reports, answers, and example values.
- Do not use or add real customer, company, employee, account, or personal data.
- Keep controlled anomalies explainable and reflected in the scenario manifest.
- Do not present correlation as proof of a root cause; retain human validation in all flows.

## Financial correctness

- Add tests for every calculation and transformation introduced.
- Explicitly test financial reconciliation and unresolved balance handling.
- Preserve period, calendar, currency, scope, and data-freshness context in calculations and outputs.
- Do not introduce FX conversion or assume an unapproved fiscal calendar.
- Do not treat an expected illustrative number or formula from the solution brief as an approved financial definition.
- Label proposed formulas as "Demo assumption — requires approval" until a finance owner approves them.

## Microsoft Fabric and integration values

- Keep Microsoft Fabric environment values, workspace values, lakehouse names, semantic-model names, MCP configuration, and channel configuration configurable.
- Never hard-code tenant IDs, workspace IDs, secrets, credentials, API keys, or other environment-specific identifiers.
- Never invent product features, API capabilities, authentication flows, or deployment commands.
- Base implementation assumptions only on requirements and capabilities confirmed for the target environment.

## Security and governance

- Never commit secrets or credentials.
- Use synthetic data unless the scope is explicitly and separately changed to include authorized data.
- Preserve least-privilege access and do not broaden permissions, sharing, or audiences without approval.
- Keep human judgment and evidence validation in reports and AI flows.

## Verification

- Add or update tests for calculations and transformations.
- Validate financial reconciliation, scenario expected results, and source-data freshness.
- Verify documentation remains consistent with implementation behavior.
- Do not claim deployment, provisioning, or integration success unless it was actually performed and verified.
