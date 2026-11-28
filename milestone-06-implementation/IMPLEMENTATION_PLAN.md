# Milestone 6: Implementation Plan

**Status:** Proposed. Pending team approval (Ella Todd for governance and implementation; Evelyn Teoyotl Rojas coordinating the final deck).
**Feeds:** Slide 11 (Implementation Roadmap). **Built on:** [WOC Marketing Information Design System](WOC_Marketing_Information_Design_System.docx).

## Goal

Pilot a measurement process that connects channel spending, customer records, and sales records, so WOC can calculate verified new-customer CAC instead of relying on platform-reported cost per conversion. Start small, check data quality first, and scale only after the pilot shows the data can be trusted.

## Phased plan

| Phase | Timing | Owner (WOC role, to confirm) | Actions | Success measure |
|---|---|---|---|---|
| **1. Organize and validate** | Days 1-30 | Marketing and Finance leads | Inventory data sources; agree on definitions of "new customer" and attribution; import existing marketing data; use the current SQL queries and Tableau dashboard as the reporting baseline | Metric dictionary signed off by Marketing and Finance |
| **2. Connect customer and sales records** | Days 31-90 | Data analyst with IT | Add customer and transaction data with appropriate identifiers and permissions; pilot **one channel, Email Newsletter**; check for duplicates; review exceptions weekly | Share of Email purchases and new customers that can be reliably matched to campaigns; discrepancies between marketing reports and sales records, tracked and resolved |
| **3. Automate and improve** | Months 4-12 | Marketing director | Schedule data refreshes; add channels one at a time; train managers; consider additional integration tools only when the benefit justifies the cost | Channels covered; budget meetings that use the joined dashboard; hours spent preparing reports, compared with the pre-pilot baseline |

**Expansion gate:** Additional channels are added only after the Email pilot's match rate, discrepancy resolution, manager adoption, and risks have been reviewed.

Verified CAC is reported for a channel only when its customer and sales records are reliably linked. Until then, the dashboard labels the figure "cost per conversion."

## Pilot channel: Email Newsletter (proposed)

Email had the lowest reported cost per conversion in the team's Tableau analysis ($2.91, versus $12.87 for Instagram Ads, $40.55 for Google Search, and $41.53 for Local Radio; Sept 2025 to May 2026). It is also an owned channel, so matching its conversions to customer records is likely more practical than for paid channels. Email accounts for about 76% of reported conversions, and some of those may be existing customers, which is exactly what the pilot is designed to check. Instagram Ads would be the paid-channel comparison after the pilot. These are cost-per-conversion figures, not verified CAC.

## Technology approach

Start with a cloud-hosted relational database (PostgreSQL or MySQL), basic imports or scheduled scripts, SQL for organizing the data, and Tableau for reporting. Enterprise data warehouses, commercial integration platforms, and reverse ETL tools wait until WOC has a clear need. This reuses the team's existing SQL and Tableau work.

## Adoption and change management

- **Challenge:** Analysts and managers may keep relying on platform dashboards out of habit, and may treat cost per conversion as CAC.
- **Training action (Phase 1-3):** A short walkthrough of cost per conversion versus CAC, then training for managers when the dashboard goes live.
- **Countermeasure:** A monthly dashboard review where budget decisions cite the joined data, with a named analyst owning the exception queue.

## Governance during rollout

- Role-based access and limits on how much personal customer information is stored.
- A manager verifies any AI-generated flag or recommendation before it affects reporting or budget decisions.
- Daily imports support daily refreshed reporting, not real-time information.

## Assumptions and limits

- Owners are proposed WOC roles, not confirmed named people.
- The four-table SQL schema is a proposed design. The customer and sales tables have not been populated with actual records.
- Cost estimates from the AI-assisted analysis are not vendor quotes. Software cost excludes staff time, maintenance, and security.
- No numeric targets are set. The pilot establishes baselines for match rate, discrepancies, and reporting time before targets are agreed.

## Open items before approval

- [X] Team confirms Email as the pilot channel
- [ ] Ella confirms WOC roles and owners
- [X] Team approves phases and success measures
- [x] Slide 11 updated to match this file
