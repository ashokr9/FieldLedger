# FieldLedger

**Construction operations · Workforce analytics · Project reporting**

A site manager needs to know who turned up. Finance needs to know which shifts to pay. FieldLedger connects those decisions through a shared daily register across five construction sites.

![FieldLedger dashboard illustration showing 122 people present across five sites and AED 431,418.06 in monthly labour costs](operations.png)

## Explore a shift correction

The examples use a fixed snapshot of **24 December 2026**. All people, projects and financial figures are synthetic. Open each question to see how the figures connect.

<details>
<summary><strong>1 · Why are six people missing from the attendance count?</strong></summary>

The register contains 128 employees. Of those, 122 were present, four were absent and two were on paid leave. That gives an attendance rate of **95.3%**. The two people on leave still accrue base pay.

A manager can ask the assistant “Who was absent at Reem Heights?” and follow up with “What about yesterday?” The assistant keeps the site selected while changing the day.

</details>

<details>
<summary><strong>2 · What changes if one absence should have been paid leave?</strong></summary>

Consider employee 46 at Reem Heights. The example uses a monthly salary of AED 3,050 and a daily rate of one thirtieth of that salary. The manager reviews the proposed correction before saving it.

| Measure | Before | After approval |
|---|---:|---:|
| Present | 122 | 122 |
| Absent | 4 | 3 |
| On leave | 2 | 3 |
| Labour accrued this month | AED 431,418.06 | AED 431,519.73 |

The paid day adds **AED 101.67**. The attendance rate stays the same. The correction changes payroll and the project breakdown together, and the application records the action in the audit log.

</details>

<details>
<summary><strong>3 · How would a planner estimate next week's labour cost?</strong></summary>

Using the original snapshot, the last seven days cost AED 127,162.50 and the preceding seven cost AED 124,313.75. The difference is **AED 2,848.75**.

Averaging those weeks gives a seven-day estimate of **AED 125,738.13**. This assumes recent staffing patterns continue. A new contract or a change in shifts would make the estimate less useful.

</details>

## Engineering decisions

| Area | Design |
|---|---|
| Data | SQLite stores one shift per employee per day and retains the project where the work took place. |
| Finance | JavaScript calculates pay in integer fils. The assistant retrieves amounts from the same records used in reports. |
| Assistant | Local rules select supported operations. Optional language model routing can classify questions. Edits require a separate approval step. |
| Reporting | Excel workbooks include numeric amounts, filters and subtotals that respond to filtering. |
| Verification | 27 automated tests cover calculations, dates, role checks, conversational context and server behaviour. |

This is a guided walkthrough of a private application. The illustration uses demonstration data. Payroll assumptions are simplified for the example.
