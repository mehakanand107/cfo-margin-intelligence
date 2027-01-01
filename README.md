# CFO Margin Intelligence

CFO Margin Intelligence is a proposed Microsoft Fabric demonstration for investigating why retained margin differs from booked margin using entirely synthetic retail and trade-account data.

The demonstration is intended to help finance users:

1. Review weekly revenue and retained-margin movement.
2. Identify stores and trade accounts contributing most to the margin gap.
3. Examine rebate, freight, or cost discrepancies associated with that movement.
4. Review supporting evidence and a recommended investigation target.

## Demonstration architecture

The proposed flow is:

`Synthetic sources -> Microsoft Fabric Lakehouse -> Bronze -> Silver -> Gold star schema -> Power BI semantic model -> Power BI validation report`

Prepared Gold data also supports AI and verified answers through one Fabric data agent, Fabric IQ Data MCP, Copilot Studio, and Microsoft 365 Copilot or Teams. The proposed architecture and detailed assumptions are documented in [docs/solution-brief.md](docs/solution-brief.md).

## Synthetic-data policy

- No real customer, company, employee, account, or other personal data is permitted.
- Every data entity and result label must identify its synthetic/demo-only status.
- Synthetic generation uses a fixed seed for deterministic output.
- Anomaly patterns are controlled and explainable.
- A scenario manifest records the expected demo results.
- Correlation is never presented as a confirmed root cause; finance users must validate findings.

## Repository status

This repository currently contains documentation only. It does not contain implementation code, deployment definitions, credentials, tenant configuration, or provisioned Microsoft Fabric resources.

## Planned phases

1. **Approve demo assumptions:** financial measures, fiscal period/calendar, currency/FX policy, security scope, and scenario ownership.
2. **Define and generate synthetic data:** agree data contracts and fixed-seed anomaly scenarios.
3. **Build and validate data layers:** implement Bronze, Silver, and Gold transformations, reconciliation tests, and the validation report.
4. **Prepare AI access:** configure the semantic model, Fabric data agent, and governed MCP integration.
5. **Integrate the user channel:** pilot Copilot Studio, Microsoft 365 Copilot, or Teams with evidence and approval controls.

No phase beyond documentation is authorized until the unresolved decisions in the solution brief receive human approval.
