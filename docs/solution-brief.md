# CFO Margin Intelligence Solution Brief

## Executive summary

CFO Margin Intelligence is a proposed Microsoft Fabric demonstration that helps finance users investigate why retained margin differs from booked margin using entirely synthetic retail and trade data. It shows weekly revenue and retained-margin movement, store and trade-account contributions, rebate/freight/cost discrepancies, supporting evidence, and an investigation target. Correlation never proves root cause; human finance validation remains required.

The proposed architecture uses synthetic datasets, a Fabric Lakehouse with Bronze, Silver, and Gold layers, a Gold star schema, a Power BI semantic model and validation report, prepared AI data, one Fabric data agent, Copilot Studio through Fabric IQ Data MCP, and Microsoft 365 Copilot or Teams.

Every formula and illustrative answer in this brief is synthetic/demo-only. **All proposed metric formulas are “Demo assumption — requires approval” and are not approved accounting or business definitions.**

## Business problem and target audience

Finance teams need to reconcile why retained margin differs from booked margin and determine where to investigate. The demonstration separates movement, underlying adjustments, evidence, and uncertainty.

Primary audiences are finance/FP&A, finance operations, retail operations, demonstration administrators, and data stewards. External sharing, entitlements, and approval levels are unresolved.

## In-scope and out-of-scope items

### In scope

- Deterministic synthetic retail/trade datasets.
- Bronze, Silver, and Gold Lakehouse layers.
- Gold star schema and Power BI semantic model.
- Required measures and reconciliation tests.
- Power BI validation report and scenario manifest.
- One Fabric data agent and proposed Fabric IQ Data MCP integration.
- Copilot Studio, Microsoft 365 Copilot, or Teams as proposed channels.
- Evidence, investigation targets, and human-validation guidance.

### Out of scope

- Real customer, company, employee, account, or personal data.
- Production integration, deployment, or provisioning.
- Production-grade security certification.
- Automated causal attribution or financial actions.
- Approved accounting policies or authoritative fiscal-calendar definitions.
- FX conversion or trading.
- Credentials, tenant IDs, workspace IDs, secrets, or fabricated API commands.
- Unconfirmed Fabric, Copilot, or MCP capabilities.

## User journey

1. The user selects a reporting period.
2. The solution states period, calendar basis, currency, scope, and data freshness.
3. Revenue and retained margin are compared to an approved prior period.
4. Stores and trade accounts are ranked by margin-gap contribution.
5. Rebate, freight, and cost evidence is examined.
6. The system presents a traceable investigation target and reconciliation status.
7. A finance human validates findings before any conclusion or action.

Every answer must identify synthetic/demo-only data and state that correlation does not prove root cause.

## Functional requirements

- FR-01: Generate Sales, Trade-Account Agreements, Rebate Settlements, Freight Charges, Stores, Products, and Financial Calendar datasets.
- FR-02: Use a fixed seed and record the seed and scenario results in a manifest.
- FR-03: Label all synthetic entities and generated answers clearly.
- FR-04: Include controlled, explainable anomalies.
- FR-05: Support period, currency, scope, and freshness context.
- FR-06: Provide Net Revenue, Booked Margin, Retained Margin, Margin Gap, Margin Gap Percentage, Rebate Variance, Freight Variance, week-over-week movement, and year-over-year movement.
- FR-07: Reconcile Margin Gap to underlying adjustments.
- FR-08: Rank stores and trade accounts by margin-gap contribution.
- FR-09: Identify the largest rebate variance and widest store margin gap.
- FR-10: Trace evidence to source or Gold records.
- FR-11: Present investigation targets without confirmed-cause language.
- FR-12: Answer all five hero questions with period, currency, scope, freshness, and caveats.
- FR-13: Keep environment values configurable and externalize Fabric/MCP settings.

## Nonfunctional requirements

- **Deterministic:** fixed seeds and manifests reproduce the same synthetic results.
- **Reproducible:** source contracts and transformations support repeatable tests.
- **Traceable:** semantic-model results link to Gold facts.
- **Reconciliable:** results tie to adjustments within an approved demo tolerance.
- **Accessible:** reports and AI output use clear labels and explain assumptions.
- **Secure:** access follows an approved identity and least-privilege model.
- **Configurable:** environment values are not embedded in source or deployment commands.
- **Explainable:** anomalies and results use plain language.
- **Testable:** calculations and transformations have repeatable automated tests.
- **Auditable:** period, currency, freshness, scenario, and evidence values are reviewable.
- **Governed:** no fabricated product features or deployment commands are represented as confirmed.

## Proposed architecture

```text
Synthetic source datasets
  -> Microsoft Fabric Lakehouse
  -> Bronze: source-preserving records and ingestion metadata
  -> Silver: conformed, cleaned, and validated records
  -> Gold: dimensions, fact tables, and reusable measures
  -> Power BI semantic model
  -> Power BI validation report
  -> Prepared AI/verified-answer data
  -> One Fabric data agent
  -> Copilot Studio using Fabric IQ Data MCP
  -> Microsoft 365 Copilot or Teams
```

The validation report is the evidence and reconciliation surface. The AI route should cite or link to verified results. Fabric, data-agent, MCP, Copilot Studio, and Teams capabilities and permissions require environment-level approval.

## Source data contracts

### Common properties

Unless an approved contract supersedes them, each synthetic data product carries:

- `period_id` or an explicitly defined reporting-period identifier;
- `currency_code` as an explicit property;
- `data_freshness_timestamp`;
- `synthetic_flag = true`;
- `source_system = synthetic-demo`;
- deterministic surrogate keys.

No cross-currency total or FX conversion is authorized here.

### Sales transactions

Required fields include `sales_transaction_id`, `store_id`, `account_id`, `product_id`, `transaction_date`, `period_id`, `currency_code`, `gross_revenue_amount`, `discount_amount`, `booked_margin_amount`, `retained_margin_amount`, `sales_quantity`, and `synthetic_flag`.

- **Demo assumption — requires approval:** transaction currency is the reporting currency; no FX conversion is performed.
- **Demo assumption — requires approval:** positive amounts represent benefit to booked or retained margin unless a separate adjustment contract states otherwise.

### Trade-account agreements

Required fields include `agreement_id`, `account_id`, `product_id` or scope, `period_id`, `currency_code`, `rebate_rate`, `rebate_basis`, `freight_terms`, effective dates, and `synthetic_flag`.

### Rebate settlements

Required fields include `settlement_id`, `account_id`, `agreement_id`, `period_id`, `currency_code`, `expected_rebate_amount`, `actual_rebate_amount`, `settlement_status`, `settlement_date`, and `synthetic_flag`.

### Freight charges

Required fields include `freight_charge_id`, `store_id`, `account_id`, `shipment_id`, `period_id`, `currency_code`, `expected_freight_amount`, `actual_freight_amount`, `charge_type`, and `synthetic_flag`.

### Stores

Required fields include `store_id`, `store_name_synthetic`, `region_synthetic`, `store_status`, and `synthetic_flag`. Names and regions must be demonstrably synthetic.

### Products

Required fields include `product_id`, `product_name_synthetic`, `category_synthetic`, `cost_category`, and `synthetic_flag`.

### Financial calendar

Required fields include `period_id`, `calendar_date`, `reporting_year`, `reporting_period`, `week_label`, `period_start_date`, `period_end_date`, `calendar_type`, `prior_period_id`, `year_prior_period_id`, `currency_code`, and `synthetic_flag`.

The calendar must state whether it is Gregorian, retail 4-5-4, fiscal, or another approved basis. This brief makes no fiscal-calendar assumption.

## Gold star-schema proposal

### Dimensions

- `DimDate`: date, week, reporting period, reporting year, and approved calendar attributes.
- `DimStore`: synthetic store identifier and demo attributes.
- `DimAccount`: synthetic trade-account identifier and demo attributes.
- `DimProduct`: synthetic product identifier and demo attributes.
- `DimAgreement`: synthetic agreement, rebate basis, freight terms, and effective scope.
- `DimPeriod`: period, dates, calendar type, currency, and freshness.

### Facts

- `FactSales`: synthetic sales fact or approved aggregation grain.
- `FactRebateSettlement`: synthetic settlement fact or approved aggregation grain.
- `FactFreightCharge`: synthetic freight fact or approved aggregation grain.

### Relationships

- `FactSales` relates to `DimDate`, `DimStore`, `DimAccount`, and `DimProduct`.
- `FactRebateSettlement` relates to `DimDate`, `DimAccount`, `DimAgreement`, and reporting-period attributes.
- `FactFreightCharge` relates to `DimDate`, `DimStore`, `DimAccount`, and reporting-period attributes.

**Demo assumption — requires approval:** all fact grains and relationship cardinalities must be approved before implementation.

## Metric definitions and formulas

- **Net Revenue** — **Demo assumption — requires approval:** `Net Revenue = gross sales revenue - discounts and approved revenue reductions`.
- **Booked Margin** — **Demo assumption — requires approval:** `Booked Margin = booked revenue - booked cost`.
- **Retained Margin** — **Demo assumption — requires approval:** `Retained Margin = booked margin - booked adjustments + settlement adjustments`.
- **Margin Gap** — **Demo assumption — requires approval:** `Margin Gap = Booked Margin - Retained Margin`.
- **Margin Gap Percentage** — **Demo assumption — requires approval:** `Margin Gap Percentage = Margin Gap / Booked Margin`, with an approved zero-denominator result.
- **Rebate Variance** — **Demo assumption — requires approval:** `Rebate Variance = actual rebate settlement - expected rebate settlement`.
- **Freight Variance** — **Demo assumption — requires approval:** `Freight Variance = actual freight charges - expected freight charges`.
- **Week-over-week movement** — **Demo assumption — requires approval:** `WoW Movement = current selected week - previous selected week`.
- **Year-over-year movement** — **Demo assumption — requires approval:** `YoY Movement = current period - comparable approved prior-year period`.

No formula is an approved financial definition. Sign, rounding, currency, cancellation, reversal, zero-denominator, and partial-period rules remain unresolved.

### Reconciliation rule

**Demo assumption — requires approval:** `Margin Gap = rebate variance + freight variance + other retained-margin adjustments`, with an approved sign convention.

The reconciliation must show adjustment types, rounding, exceptions, and unexplained gaps; no balance may be silently absorbed.

## Synthetic anomaly scenarios

The scenario manifest must contain scenario ID, fixed seed, period, currency, scope, expected metrics, source records, affected entities, and data-freshness timestamp.

| Scenario | Synthetic anomaly | Intended investigation effect |
|---|---|---|
| REBATE-001 | One account has an adverse rebate settlement | Rebate variance contributes to a wider margin gap |
| REBATE-002 | One account has a favorable rebate settlement | The account offsets, rather than explains, adverse movement |
| FREIGHT-001 | One store has freight above expectation | Freight variance becomes a store-level investigation target |
| COST-001 | One product cost band is unusually adverse | Cost discrepancy appears as evidence, not a confirmed cause |
| STORE-001 | One store combines adverse freight and lower retained margin | The store is ranked for investigation |
| ACCOUNT-001 | One account combines adverse rebate and revenue movement | The account is ranked for investigation |
| CALENDAR-001 | Partial-period or boundary data is present | The report shows completeness and period caveats |

## Expected answers for the five hero questions

The following are intended result shapes only; all values and entities are synthetic/demo-only.

### 1. How did revenue and retained margin move this week?

Intended result: show current and comparable-period Net Revenue and Retained Margin, approved movement values, period, calendar basis, currency, scope, freshness, and the synthetic caveat. No illustrative number is approved here.

### 2. Which stores and accounts contributed most to the margin gap?

Intended result: rank synthetic stores and accounts by approved margin-gap contribution, show evidence count and component values, and describe them as investigation targets. No illustrative identity or number is approved here.

### 3. Which account has the largest rebate variance?

Intended result: identify the synthetic account under an approved ranking rule, show expected/actual/variance values in its declared currency, link agreement and settlement evidence, and state that finance validation is required. No illustrative identity or number is approved here.

### 4. Which store has the widest margin gap?

Intended result: identify the synthetic store under the approved formula and sign convention, show booked margin, retained margin, margin gap, optional approved percentage, and contributing evidence. No illustrative identity or number is approved here.

### 5. What evidence should finance investigate next?

Intended result: show the selected investigation target, linked synthetic records, reconciliation status, unexplained variance, and a plain-language validation step. Avoid confirmed-cause language.

Human approval is required for action thresholds and ownership of scenario expected results.

## Trust, security, and governance assumptions

- All data and entities are synthetic and must remain visibly labeled.
- No real customer, company, employee, account, credential, or personal data is allowed.
- A secured environment would use Microsoft Entra identity and least privilege.
- Fabric, semantic-model, MCP, Copilot Studio, and channel permissions require a documented role model.
- AI answers must distinguish verified data from proposed interpretation.
- A finance owner must validate discrepancies before operational or accounting action.
- The solution does not confirm fraud, breach of contract, or a business root cause.
- Secrets, tenant IDs, workspace IDs, API keys, and environment-specific identifiers must not be committed.

Unresolved governance questions include audience, external sharing, retention, classification, access roles, residency, evidence export, audit logging, and approval records.

## Acceptance criteria

- AC-01: Only approved documentation is present and no real or unapproved data is used.
- AC-02: Synthetic/demo-only labels remain visible across reports and answers.
- AC-03: Generation uses a documented fixed seed and scenario manifest.
- AC-04: Controlled anomalies and expected result shapes are documented.
- AC-05: Bronze, Silver, and Gold transformations are reproducible and tested.
- AC-06: Every financial metric is traceable to its demo formula and source facts.
- AC-07: Margin Gap reconciles to underlying adjustments within an approved tolerance.
- AC-08: Answers state period, calendar basis, currency, scope, and freshness.
- AC-09: No hero answer asserts a confirmed cause or uses correlation as proof.
- AC-10: The report and AI route return the five hero result shapes.
- AC-11: Environment values are configurable and no secrets or identifiers are committed.
- AC-12: Fabric and Copilot integration relies only on confirmed capabilities.
- AC-13: Documentation changes with implementation behavior.

## Test strategy

- **Unit tests:** metric calculations, sign, rounding, negative values, partial periods, zero denominators, calendar mapping, and currency display.
- **Transformation tests:** Bronze source preservation, Silver deduplication and referential integrity, and Gold grain and relationships.
- **Reconciliation tests:** Margin Gap equals approved adjustments within tolerance; rebate and freight totals tie to source facts; unexplained gaps remain visible.
- **Scenario tests:** fixed-seed repeatability, anomaly presence, hero result shapes, and synthetic labels.
- **Integration tests:** semantic-model values match report evidence, the Fabric agent and MCP use authorized scopes, and the channel requires approved permissions.
- **Security tests:** no secrets or environment identifiers are committed and access follows the approved role model.

## Phased implementation plan

1. **Governance and measure approval:** approve fiscal period/calendar, currency/FX, metrics, reconciliation, audience, roles, and expected-result ownership.
2. **Synthetic source contracts:** approve schemas, grains, fixed seed, scenario manifest, controlled anomalies, and synthetic naming rules.
3. **Lakehouse Bronze and Silver:** build repeatable ingestion and transformations with lineage and quality tests.
4. **Gold and semantic model:** create the proposed star schema, measures, reconciliation, and report evidence.
5. **Validation report:** implement the five hero views and reconciliation diagnostics.
6. **AI and verified-answer preparation:** expose approved semantic-model information and evidence with traceable guardrails.
7. **Fabric data agent and MCP integration:** integrate one agent only after supported capabilities and permissions are confirmed.
8. **Copilot Studio or Teams pilot:** connect the approved channel and add explicit human-validation prompts.
9. **Acceptance and handoff:** run tests, document unresolved items, and obtain finance-owner sign-off before expansion.

Implementation is not authorized until unresolved decisions are resolved or explicitly accepted as future work.

## Risks, assumptions, and unresolved decisions

### Risks

- Unapproved metric definitions could imply authoritative accounting behavior.
- Correlation could be misinterpreted as cause.
- Unlike or incomplete periods could distort movement.
- Cross-currency sums could misrepresent financial results.
- AI could cite stale or unverifiable evidence.
- Fabric/MCP capabilities or permissions could differ by environment.
- Synthetic patterns could be mistaken for real company patterns.
- Excessive access could expose financial data beyond the intended audience.

### Assumptions

- The initial demo has no real data sources.
- Fixed seed and scenario manifest are the repeatability mechanism.
- The proposed Gold grain is not an approved enterprise model.
- The validation report is the primary evidence surface.
- Human finance review is required for every investigation recommendation.
- The demonstration is not a source of accounting policy.

### Unresolved decisions requiring human approval

- Approved financial definitions and sign conventions for all required measures.
- Fiscal calendar or period approach, including comparable-period and 4-5-4 or Gregorian choice.
- Reporting currency, supported currencies, FX treatment, and cross-currency policy.
- Margin Gap components, rounding, tolerance, and unexplained-balance behavior.
- Store, account, product, and fact grains.
- Zero-denominator, partial-period, reversal, cancellation, and missing-data rules.
- Scenario owner and approver for expected answer values.
- Ranking rules for account rebate variance and store margin gap.
- Audience, security scope, role model, sharing, retention, and residency.
- Fabric environment value ownership and configuration management.
- Confirmed Fabric data-agent capabilities and MCP permissions.
- Copilot Studio and Microsoft 365 Copilot or Teams permissions and response boundaries.
- Evidence retention, audit requirements, and human-validation workflow ownership.
