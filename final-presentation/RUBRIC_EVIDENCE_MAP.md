# WOC Marketing — Final rubric and evidence map

**Checked against the current GitHub folder contents, November 14, 2026.** This describes uploaded evidence versus missing or unverified work. The detailed rubric allocates **15 points to GitHub** and **85 to the presentation**; its closing text also includes a conflicting 20/80 reference.

| Slide | Grading category | Present evidence | Still required |
|---|---|---|---|
| 1–3 | B1 — Problem framing, strategy (15) | WOC problem statement and [root README](../README.md) | Confirm measurable business value and link the rationale clearly to actual Tableau results |
| 4 | B2 — Dashboard and insights (15) | [Sean Siracusa's Tableau dashboard](../milestone-01-tableau/WOC_Marketing_Dashboard.png) and [analysis](../milestone-01-tableau/WOC_Tableau_Performance_Analysis_Revised_Sean.docx); real image appears in the editable deck | Verify reporting period and clearly explain the distinction between cost per conversion and CAC |
| 5 | B3 — Current state (part of 15 across Slides 5–7) | [SQL artifacts](../milestone-02-sql/) | Confirm an actual process map with handoffs and bottlenecks; the draft process is conceptual |
| 6 | B3 — Future state | [SQL relationship image](../milestone-02-sql/sql_foreign_key_relationships.png) | Confirm joins, customer identity, attribution rules, and feasibility |
| 7 | B3 — Platform choice | [Wix/cloud folder](../milestone-03-wix-cloud/) | **Kallie:** add screenshots and an evidence-backed comparison of cost, fit, scalability, and risk |
| 8 | B4 — AI/CRM automation (10) | [AI/CRM test plan and results](../milestone-06-implementation/AI_CRM_TEST_PLAN.md): [Sample data](../milestone-06-implementation/AI_TEST_SAMPLE_DATA.csv), [WOC dataset](../milestone-06-implementation/WOC_MARKETING_DATASET.csv), and screenshots of both responses are committed in the same folder | Tests run and documented by **Evelyn Teoyotl Rojas**. Single runs by one AI tool (tool name and date in the test plan); team to review before presenting. Update Slide 8 to show the real results  **Test A** on a fictional 20-record sample with 5 planted problems (AI caught 5/5 with 0 false alarms and escalated the near-duplicate to a human) and **Test B** on the real WOC dataset (AI mislabeled cost per conversion as CAC, the documented failure case); includes escalation rules and the human approval rule. |
| 9 | B5 — Risks and governance (10) | [Unrated working template](../milestone-05-cybersecurity/RISK_REGISTER_TEMPLATE.md) | **Ella:** provide at least three assessed likelihood/impact scores and practical controls in the final register |
| 10 | B6 — AI-assisted prototype (10) | [Shawn Parkin's CAC calculator](../milestone-04-backend/cac-calculator.html), [AI log](../milestone-04-backend/PROMPT_LOG.md), and actual screenshot and video in the 11-slide Google Slides deck | Shawn reports **5/5 manual Chrome tests passed**; [the ~28-second live browser recording](https://drive.google.com/file/d/1PehbrF5-JSJDL8b5y9qeaOM6VpJAOQhC/view) and [screenshot](https://drive.google.com/file/d/1fOs3_Kf23xJ7hUCvGlJ5MmnERNEv7E8x/view) are available. Slide 10 now includes both media items; the Google Drive files permit viewer access by link. Shawn confirmed the mobile website and calculator worked on his phone; this completes his student-reported prototype QA |
| 11 | B7 — Rollout (5) | [Information-design file](../milestone-06-implementation/WOC_Marketing_Information_Design_System.docx) and [proposed implementation plan](../milestone-06-implementation/IMPLEMENTATION_PLAN.md) (Email pilot, three phases, owners, success measures, adoption step) | **Ella/Evelyn:** approve owners and success measures; team confirms Email as the pilot channel; Slide 11 updated to match the plan |
| All | B8 — Communication (5) | [Editable 11-slide Google Slides draft](https://docs.google.com/presentation/d/1JiU53bI1YgGB2jtGWRkKk16eN0A1mvKlJ7MuFDC2BTY/edit) | Rehearse, validate all claims, confirm sharing permissions, and commit final PPTX to this folder |

## GitHub criteria (15 points)

- **A1: Progressive development (5):** Real commits and iterations are visible, but much of the initial milestone upload was clustered near the end of the semester. Preserve authentic timestamps and messages; do not rewrite earlier history.
- **A2: Artifact completeness (5):** All six milestone folders exist. **Wix screenshots, final risk register, finalized rollout, and AI/CRM interaction evidence remain outstanding** in the repository.
- **A3: README and navigation (5):** The [root README](../README.md) explains the Marketing track, business problem, available artifacts, owners and honest completion status.

## Useful direct links

- [Live-site address to verify](https://shawncparkin.github.io/WOC-Marketing/)
- [Calculator source](../milestone-04-backend/cac-calculator.html)
- [Sean's dashboard](../milestone-01-tableau/WOC_Marketing_Dashboard.png)
- [Prototype AI log and external screenshot references](../milestone-04-backend/PROMPT_LOG.md)
- [Editable presentation draft](https://docs.google.com/presentation/d/1JiU53bI1YgGB2jtGWRkKk16eN0A1mvKlJ7MuFDC2BTY/edit)
- [AI/CRM test plan and results](../milestone-06-implementation/AI_CRM_TEST_PLAN.md)
- [Proposed implementation plan](../milestone-06-implementation/IMPLEMENTATION_PLAN.md)

**Reporting integrity:** Do not present fictional calculator values as WOC findings or call platform cost per conversion a verified first-time-customer CAC.
