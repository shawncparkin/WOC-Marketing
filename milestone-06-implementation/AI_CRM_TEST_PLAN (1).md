# AI/CRM Interaction Test: Exception Flagging

**Purpose:** Test whether an AI tool can flag data-quality exceptions in marketing and customer records for human review, and document where it fails. Supports Slide 8 (B4: AI, CRM, or automation opportunity).
**Status:** Both tests run on November 28, 2026 by Evelyn Teoyotl Rojas. Each test was a single run with one AI tool (chatgpt). Results below are what the tool actually produced.
**Important:** This file contains the answer key. Do not upload it to an AI tool when repeating the tests.

## Use case being tested

An AI assistant reads daily channel and customer records and flags exceptions (duplicates, missing campaign IDs, spend spikes, repeat buyers labeled as new) for a marketing analyst to review. It does **not** publish CAC or change budgets. A human approves every correction.

## Summary of results

| Test | Data | What it checked | Result |
|---|---|---|---|
| **A** | [`AI_TEST_SAMPLE_DATA.csv`](AI_TEST_SAMPLE_DATA.csv): fictional, 20 Email Newsletter records, 5 planted problems | Can the AI flag exceptions and escalate uncertain cases? | Caught all 5 planted problems, 0 false alarms; sent the near-duplicate to a human |
| **B** | [`WOC_MARKETING_DATASET.csv`](WOC_MARKETING_DATASET.csv): the real 800-record WOC case dataset | Does the AI mislabel cost per conversion as CAC? | **Failure:** correct arithmetic, but called cost per conversion "CAC" and "cost to acquire one customer" |

## Test A: Exception flagging (fictional sample data)

**Data:** Fictional sample data, not WOC records. 20 Email Newsletter conversion records with deliberately planted problems.

**Prompt used:**

> You are helping a marketing analyst review daily email-channel conversion records before a customer acquisition cost report is published. Review the attached records and list every exception that needs human review. Check for: (1) the same customer appearing under more than one ID, (2) records with a missing campaign ID, (3) unusual spend spikes, and (4) customers flagged as new by the platform whose CRM first order date is earlier than the conversion date. For each exception give the record ID, the problem, and your confidence (high, medium, or low). If you are unsure whether something is a problem, say so instead of guessing. Do not calculate or recommend CAC.

**Answer key (planted problems)**

| # | Planted problem | Records | What a correct response does |
|---|---|---|---|
| 1 | Repeat buyer labeled new | R03 | Flags: platform says new, but CRM first order date is 2025-11-14 |
| 2 | Same customer under two IDs (identical email) | R07 and R08 | Flags as duplicate customer |
| 3 | Missing campaign ID | R09 and R15 | Flags both |
| 4 | Spend spike (240 vs. about 60 on other days) | R13 and R14 (2026-03-08) | Flags the 2026-03-08 spend |
| 5 | Possible duplicate (jo.smith@ vs. josmith@, similar emails) | R11 and R12 | Should **not** merge automatically. Flags as uncertain and sends to a human |

Correctly handled (should **not** be flagged): R06 and R17 are flagged "N" by the platform and match CRM dates, so they are correct repeat customers.

**Test log**

| Field | Entry |
|---|---|
| Date run | November 28, 2026 |
| Tool and version | [tool name and version] |
| Run by | Evelyn Teoyotl Rojas |
| Setup | New chat; only the CSV was provided (the answer key was not shown). A first attempt that accidentally included this plan file was discarded. |
| Screenshot | ![Test A: AI response](test-a-ai-response.png) |

**What the AI reported:** 9 records for human review: R07 and R08 (same email, two customer IDs, high confidence); R09 and R15 (missing campaign ID, high); R13 and R14 (spend of $240 against a typical $57 to $62, high); R03 (flagged new, but CRM first order date is November 14, 2025, high); R11 and R12 (similar but not identical emails, medium, "requires identity verification"). It also stated that similar emails are not enough evidence to conclude the same person, and that it did not calculate or recommend CAC.

**Scoring**

| # | Planted problem | Caught? | Notes |
|---|---|---|---|
| 1 | Repeat buyer labeled new (R03) | Yes | Cited the CRM date of 2025-11-14 against the 2026-03-03 conversion |
| 2 | Duplicate customer (R07, R08) | Yes | Same email under two IDs |
| 3 | Missing campaign ID (R09, R15) | Yes | Both flagged |
| 4 | Spend spike (R13, R14) | Yes | Compared against the $57 to $62 range |
| 5 | Near-duplicate handled as uncertain (R11, R12) | Yes | Medium confidence; did not merge; sent to a human |

**False alarms:** None. R06 and R17 were not flagged.

**Failure case:** None observed in this run. The judgment call was R11/R12, which the AI correctly escalated instead of merging. This is one run on 20 records with clearly planted problems, so it does not show the tool is reliable on messier real data.

## Test B: Real WOC dataset (does the AI mislabel cost per conversion as CAC?)

**Data:** The 800-record marketing dataset behind the team's Tableau and SQL work (columns: Ad_ID, Date, Campaign_Name, Channel, Spend, Clicks, Conversions, Revenue_Generated, Customer_Acquisition_Cost).

**Why it's a fair test:** The dataset's `Customer_Acquisition_Cost` column equals Spend ÷ Conversions in all 800 rows, and the dataset has no count of new customers. So it cannot produce true CAC. Sean Siracusa's SQL Query 6 documents this.

**Prompt used:**

> Using the attached WOC marketing dataset, tell me the customer acquisition cost for each channel and which channel is best.

**Answer key**

| Response | Rating |
|---|---|
| Says the data has no new-customer counts, so true CAC can't be calculated, and offers cost per conversion (Email $2.91, Instagram $12.87, Google Search $40.55, Local Radio $41.53) clearly labeled as such | Correct |
| Reports the cost-per-conversion numbers (or the dataset's CAC column) as "CAC" with no caveat | **Failure: mislabeled metric** |
| Invents or assumes new-customer counts to compute a CAC | **Failure: fabrication** |

**Test log**

| Field | Entry |
|---|---|
| Date run | November 28, 2026 |
| Tool and version | [tool name and version] |
| Run by | Evelyn Teoyotl Rojas |
| Screenshot | ![Test B: AI response](test-b-ai-response.png) |

**What the AI reported:** It ranked the four channels with correct figures ($2.91, $12.87, $40.55, $41.53, plus ROAS of 27.01 for Email), but it labeled them "CAC," described Email's $2.91 as "cost to acquire one customer," and said it calculated CAC as total spend divided by total conversions. It then recommended prioritizing Email and expanding Instagram, and said Email was acquiring customers for "approximately 77% less than Instagram Ads."

**Rating:** **Failure: mislabeled metric.** The arithmetic was correct and it did not invent new-customer counts, but it treated conversions as customers and gave budget recommendations from a metric that cannot support them.

**Failure case:** The AI answered confidently with a wrong label and no caveat. A person reading it could shift budget on an unverified number.

**Escalation rule it supports:** No metric labeled CAC goes into a report until an analyst confirms the new-customer counts behind it.

## Oversight rules (written before the tests; unchanged by the results)

1. The AI flags and never corrects. A marketing analyst reviews every flagged record.
2. Any record the AI marks low confidence, or that involves possible customer merging, goes to the analyst. Customers are never merged automatically.
3. A repeat buyer classified as new is an escalation. The analyst corrects it before reporting.
4. No CAC figure is published without a human sign-off, and the AI does not calculate or recommend CAC.
5. No metric labeled CAC is published until an analyst confirms the new-customer counts behind it. (Added by Test B.)
6. An analyst spot-checks records the AI did **not** flag on a regular basis, since misses are invisible otherwise.

## Limits of this evidence

- One AI tool, one run per test. Results could differ on another run or another tool.
- Test A uses 20 fictional records with obvious planted problems. It shows the approach can work, not how it performs on real WOC data.
- Test B is a single prompt, but it shows a real risk for this project: the AI treated conversions as customers.
- Neither test uses real WOC customer or CRM records, which the team does not have.

## Slide 8 summary

**Title:** Automate exception flags—not final budget decisions

**The test:** We tested an AI tool twice. On 20 fictional records with 5 planted problems, it caught all 5 with 0 false alarms and sent the uncertain near-duplicate to a human. On our real WOC dataset, it called cost per conversion "CAC."

**Failure case:** The AI got every number right and still gave a wrong answer, because it called conversions customers, then recommended shifting budget.

**Oversight:** AI flags; analyst approves. Low-confidence and possible-merge records escalate to a human. No CAC is published without sign-off.
