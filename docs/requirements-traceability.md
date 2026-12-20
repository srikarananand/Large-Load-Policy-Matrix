# Requirements traceability matrix: large-load protections

This project is a requirements traceability matrix (RTM). Eight policy requirements a regulator or utility might set for data centers and other large new loads are traced to 11 public energy plans. Each status is backed by a verbatim quote and a page number, and a guard rejects any quote that is not on the cited page.

> **Read with the limits in the README.** The matrix records what documents say, not what is law or tariff in force. The guard proves each quote is real, but the status labels were written in one AI-assisted session and have not been checked by a second reader.

## 1. Business question

A state energy office, regulator or utility planning team asks: **are other customers protected when data centers arrive, and how do peers handle it?** A Business Analyst answers by setting the requirements first, then tracing each one to evidence.

## 2. The requirements traced

| ID | Requirement | Question asked of each document |
|---|---|---|
| REQ-1 | Large-load demand quantified | Does it quantify expected large-load demand (MW, GW, GWh or percent) and for what year? |
| REQ-2 | Who pays for new infrastructure | Does it state who pays for generation, transmission or distribution built for large loads? |
| REQ-3 | Dedicated large-load tariff or rate class | Does it describe a separate rate class or tariff for large loads? |
| REQ-4 | Financial commitments from large loads | Does it describe minimum demand charges, long-term contracts, collateral or exit fees? |
| REQ-5 | Interconnection and study process | Does it describe a large-load interconnection, queue or study process? |
| REQ-6 | Load flexibility and curtailment | Does it describe demand response, curtailment or flexible-load terms? |
| REQ-7 | Own supply or clean-energy expectations | Does it describe bring-your-own generation, co-location, or clean or firm energy expectations? |
| REQ-8 | Siting criteria, caps or pauses | Does it describe siting criteria, caps or moratoria? |

Statuses: **Provision** = states a rule, tariff or mechanism. **Planned** = recommends, proposes or will study one. **Mentioned** = acknowledges the topic with no provision. **—** = nothing found in the retrieved pages.

## 3. The matrix

| Requirement | Dominion Energy Virginia | Virginia | New York | New Jersey | PacifiCorp | Maine | Oregon | Utah |
|---|---|---|---|---|---|---|---|---|
| REQ-1 Demand quantified | Provision | Provision | Provision | Provision | Mentioned | — | Mentioned | — |
| REQ-2 Who pays | Provision | Provision | Provision | Planned | — | — | Mentioned | — |
| REQ-3 Dedicated tariff | Provision | Provision | — | — | — | — | — | — |
| REQ-4 Financial commitments | Provision | Provision | — | — | — | — | Mentioned | — |
| REQ-5 Interconnection process | Provision | Planned | Provision | Mentioned | — | — | — | — |
| REQ-6 Flexibility | Planned | Mentioned | Mentioned | Planned | Provision | — | Mentioned | — |
| REQ-7 Own supply | Planned | Planned | — | — | Mentioned | — | — | — |
| REQ-8 Siting limits | — | — | — | — | — | — | — | — |

"—" means not found in the retrieved pages, which is not the same as not present. Maine and Utah returned almost no large-load text.

## 4. Sample traces

Every non-blank cell traces to a document, page and quote in [`outputs/results.json`](../outputs/results.json). Examples:

| Requirement | Jurisdiction | Document | Page | Evidence (start of quote) |
|---|---|---|---|---|
| REQ-3 Dedicated tariff | Virginia | 2026 Virginia Energy Plan | 42 | "The SCC has created a separate large load rate class for Dominion Energy Virginia…" |
| REQ-4 Financial commitments | Virginia | 2026 Virginia Energy Plan | 42 | "…including a 14-year contract term, minimum demand charges, collateral requirements…" |
| REQ-1 Demand quantified | New Jersey | 2024 New Jersey Energy Master Plan | 7 | "30 of the 32 GW of projected load growth by 2030 is associated with large load data center construction…" |
| REQ-6 Flexibility | PacifiCorp | 2025 Integrated Resource Plan, Vol. I | 145 | "PacifiCorp has had interruptible contracts with large load customers for many years." |
| REQ-2 Who pays | New York | 2025 State Energy Plan, Vol. I | 82 | "…interconnection process for new large loads is designed to fairly allocate energy system build-out or upgrade…" |

## 5. Findings for the business question

- Only Virginia's state plan and Dominion Energy Virginia's utility plan state all three customer protections: a dedicated rate class, financial commitments and a cost-allocation principle.
- New York states a beneficiary-pays principle and quantifies large-load demand, but names no dedicated tariff.
- No document in the set describes siting caps or pauses.
- Of 88 cells, 36 carry a claim, and all 36 quotes were verified on their cited pages.

## 6. Gaps before this could support a decision

1. A second reader marks the stratified sample in [`eval/review_sheet.csv`](../eval/review_sheet.csv) to measure label accuracy.
2. Add tariff filings, which is where adopted rules usually live, not only plans.
3. Re-run when plans are updated, since several are revised each year.
