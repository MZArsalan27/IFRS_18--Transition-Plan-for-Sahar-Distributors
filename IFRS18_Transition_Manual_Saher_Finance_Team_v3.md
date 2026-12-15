# IFRS 18 Transition Manual
## Step-by-step guide for the Finance Team, Saher Distributors Limited

**Version 3, 15 December 2026.** Amounts are in PKR million.

**Companion documents:**
- **CFO briefing paper v5.** It uses the same figures, terms and decisions as this manual.
- **`IFRS18_Mapping_Reconciliation_Workbook_Saher.xlsx`.** Staff paste the trial balance into it, and it produces every table in this manual.

**Worked example.** All figures are Saher's **actual FY2026 income statement** (year ended 30 June 2026), the closest complete year to the FY2027 comparative. When FY2027 closes, repeat every step with FY2027 figures. Items marked **[A]** are assumptions to replace with ledger data.

---

## Day-one quick start (for new and junior staff)

**What is happening.**
- From FY2028 (1 July 2027 – 30 June 2028), Saher presents its income statement under **IFRS 18**. This is required by SECP S.R.O. 2444(I)/2025.
- **Profit does not change.** Lines move into new categories.
- **FY2027 must be restated** as the comparative year.
- The first report affected is **Q1 FY2028, to 30 September 2027**.

**Your five tasks each quarter:**

1. **Paste the trial balance** into the workbook's **TB_Input** sheet, column C. Income is positive and expenses are negative. Do not change the mapping columns.
2. **Map any new account.** Add a row and choose its IAS 1 line, IFRS 18 line and nature tag from the drop-downs. If you are unsure, use the rules in Part 2.1 and ask your reviewer.
3. **Open Checks.** Every line must show **OK**.
4. **Collect the outputs:**
   - **PL_IFRS18**: the new income statement;
   - **Reconciliation**: the transition table;
   - **Nature_Note**: expenses by nature;
   - **MPM**: adjusted profit after tax;
   - **EBITDA_Covenant**: EBITDA and covenant cover;
   - **Cash_Flow**: cash flow reclassifications.
5. **Send the workbook for review**, with any new mappings highlighted.

**Three rules:**
- Bank and T-bill profit, dividends and the associate are **investing**.
- Vehicle disposal gains, scrap sales, WPPF/WWF and the supplier exchange loss stay **operating**.
- Interest on borrowings and leases is **financing**.

**FY2026 figures you should recognise:**

| Measure | Amount |
|---|---:|
| Operating profit | 1,665 (previously 1,845) |
| Profit before financing and income taxes | 1,920 |
| Profit for the year | 1,060 |
| EBITDA | 1,965 |
| Covenant cover | 4.79x |
| Adjusted profit after tax | 1,042 |

**Keep one workbook copy per period**, for example `..._Q1FY2027.xlsx`, as the audit trail. For year-to-date reports, paste the year-to-date trial balance. To get a single quarter, deduct the previous copy.

### Workbook sheet guide

| Sheet | What it does | Who edits it |
|---|---|---|
| Read_Me | Instructions and colour legend | Nobody |
| Inputs | Period label, MPM tax rate, covenant settings, cash interest and dividends | Preparer, each period |
| TB_Input | Trial-balance amounts and the fixed mapping of each account | Preparer pastes amounts. The FR Manager approves new mappings. |
| Checks | Confirms that every account is mapped and that profit agrees to IAS 1 | Nobody (read only) |
| Mapping_Rules | IFRS 18 lines, their categories, IAS 1 lines and nature tags | FR Manager only, after auditor agreement |
| PL_IFRS18, Reconciliation, Nature_Note, MPM, EBITDA_Covenant, Cash_Flow | Outputs for the reports | Nobody (formulas) |

Blue text marks inputs, and yellow cells are updated every period. Black text is formulas and must not be overwritten.

### Who to ask

| Question | Ask |
|---|---|
| Which category does an account belong to? | Financial Reporting Manager |
| Tax effect on an MPM adjustment | Tax Manager |
| Loan definitions and covenant | Treasury |
| Wording for investors or PSX | Investor Relations or Company Secretary |
| Anything the rules in Part 2.1 do not settle | Financial Reporting Manager, who agrees it with the auditors |

---

## Part 0: What IFRS 18 changes and why

The IASB issued IFRS 18 in April 2024 to replace IAS 1. Investors complained that "operating profit" meant different things at different companies, and that "adjusted" measures such as EBITDA were unaudited and inconsistently defined.

IFRS 18 makes four changes that affect Saher:

1. **Categories and subtotals.** Every income and expense line is placed in a category. Operating profit, and profit before financing and income taxes, are now defined subtotals.
2. **MPMs.** Any adjusted profit subtotal used in public communications, such as Saher's adjusted profit after tax, must be explained and reconciled in an audited note.
3. **Grouping.** Items are grouped only where they share characteristics. "Other" labels must be justified and explained. Because Saher presents expenses by function, it must also disclose five expense natures.
4. **Cash flows (amended IAS 7).** The indirect method starts from operating profit. Interest paid becomes a financing flow, and interest and dividends received become investing flows.

The SECP adopted IFRS 18 in Pakistan through **S.R.O. 2444(I)/2025**, for annual periods beginning on or after 1 January 2027. Recognition and measurement do not change, so **profit and retained earnings do not change**. The work is presentation, disclosure, systems and communication.

---

## Part 1: Transition timetable

| When | Task | Owner |
|---|---|---|
| Jan 2027 | Form the working group. Obtain the **auditors' written confirmation** of the S.R.O. effective date and early-adoption status. Record the CFO decisions (Option A EBITDA, MPM policy, lender approach). | CFO |
| Feb 2027 | **Map the general ledger** (Part 2). Document the "no specified main business activity" judgement. Run the covenant model and brief the lender. | GL Accountant, Treasury |
| Mar 2027 | **ERP changes:** add category and nature attributes to the chart of accounts. Set up the workbook. | IT, Reporting |
| Apr 2027 | **Parallel run** at the Q3 FY2027 close (31 Mar 2027). | Reporting |
| Apr–May 2027 | **Dry-run restatement** of Q1 and Q2 FY2027. Assess whether an opening balance sheet is needed. | Reporting |
| May–Jun 2027 | Auditor walkthrough of the mapping, templates, MPM note and tax method. | FR Manager |
| Jul–Aug 2027 | Close FY2027 **under IAS 1**. Restate FY2027 under IFRS 18 in parallel. | Reporting |
| Sep 2027 | FY2027 annual report discloses the expected IFRS 18 impact. The corporate briefing session pre-announces the change. | Reporting, IR |
| Oct 2027 | **First IFRS 18 report: Q1 FY2028**, with restated Q1 FY2027. | Reporting |
| Jan–Feb 2028 | Half year to 31 Dec 2027, **auditor-reviewed**. | Reporting |
| Apr 2028 | Q3 FY2028. | Reporting |
| Jul–Oct 2028 | **First IFRS 18 annual report (FY2028).** | Reporting |

Interim deadlines do not change, so the extra work must fit inside them. The Company Secretary confirms the dates each year.

---

## Part 2: Mapping each line item to its category

### 2.1 Decision rules (apply in order)

1. **Income tax?** → Income taxes.
2. **Discontinued operation?** → Discontinued operations. Saher has none.
3. **Return on an investment** (cash, deposits, T-bills, shares, associates)? → **Investing**.
4. **Borrowings** (term loan, running finance)? → **Financing**, all income and expenses. **Other liabilities** (leases, gratuity, provisions)? → **Financing for the interest element only**.
5. **Everything else** → **Operating**, including one-off items.

Saher is a distributor, so it has **no specified main business activity** (investing or lending). Write this judgement down and agree it with the auditors.

### 2.2 Mapping table (FY2026)

| Line item today (IAS 1) | FY2026 | IFRS 18 category | Action |
|---|---:|---|---|
| Revenue | 18,000 | Operating | None |
| Cost of sales (incl. inventory write-downs 45) | (14,400) | Operating | Tag write-downs INV |
| Distribution costs (incl. vehicle depreciation) | (1,350) | Operating | Tag DEP and EMP |
| Administrative expenses (incl. software amortisation) | (620) | Operating | Tag AMO and EMP. Check rent for lease interest. |
| Other income: bank deposits and T-bills | 140 | **Investing** | **Move out of operating profit** |
| Other income: dividends from listed shares | 40 | **Investing** | **Move out of operating profit** |
| Other income: gain on disposal of delivery vehicles | 30 | Operating | Relabel "Other operating income" |
| Other income: scrap sales | 100 | Operating | Relabel "Other operating income" |
| Other expenses: WPPF and WWF | (70) | Operating | Relabel. Ask the auditors whether WPPF is an employee benefit. |
| Other expenses: exchange loss on supplier payable | (25) | Operating | Relabel. It arises on a trade payable, not a borrowing. |
| Finance costs: running finance and term loan | (350) | Financing | None |
| Finance costs: lease liabilities | (60) | Financing | None |
| Share of profit of associate (30% logistics) | 75 | **Investing** | **Move above finance costs** |
| Taxation | (450) | Income taxes | None |

### 2.3 Mapping in the general ledger

1. Export **every** income-statement account. Never map at the published-line level, because "other income" mixes categories.
2. Enter each account once in **TB_Input** with its IAS 1 line, IFRS 18 line and nature tag. The nature tags are:
   - DEP (depreciation);
   - AMO (amortisation);
   - EMP (employee benefits);
   - IMP (impairment);
   - INV (inventory write-down);
   - NONE.

   The category fills in automatically from **Mapping_Rules**.
3. Split accounts that mix categories, or add sub-ledger codes.
4. Search for **hidden interest**: unwinding of provisions, gratuity net interest, and lease interest inside rent. Any found goes to financing. None was visible in FY2026 **[A]**.
5. The FR Manager reviews the mapping, and the auditors agree it.

---

## Part 3: Restating the comparative year

The workbook performs these steps automatically. Reviewers use them to check the workbook. Repeat for each quarter of FY2027 and the full year.

### Step 1: Agree the starting point

Agree the published IAS 1 statement to the trial balance:
- operating profit **1,845**;
- profit before taxation **1,510**;
- profit for the year **1,060**.

### Step 2: Split "other income" (310) and "other expenses" (95)

| Item | Amount | Category |
|---|---:|---|
| Bank deposits and T-bills | 140 | Investing |
| Dividends | 40 | Investing |
| Vehicle gain | 30 | Operating |
| Scrap sales | 100 | Operating |
| WPPF/WWF | (70) | Operating |
| Exchange loss | (25) | Operating |

### Step 3: Build the IFRS 18 statement and the transition reconciliation

| Line item | IAS 1 (published) | Reclassification | IFRS 18 |
|---|---:|---:|---:|
| Revenue | 18,000 | – | 18,000 |
| Cost of sales | (14,400) | – | (14,400) |
| Distribution costs | (1,350) | – | (1,350) |
| Administrative expenses | (620) | – | (620) |
| Other income → Other operating income | 310 | (180) | 130 |
| Other expenses → Other operating expenses | (95) | – | (95) |
| **Operating profit** | **1,845** | **(180)** | **1,665** |
| Profit on bank deposits and T-bills | – | 140 | 140 |
| Dividends from listed shares | – | 40 | 40 |
| Share of profit of associate | 75 | position only | 75 |
| **Profit before financing and income taxes** | – | | **1,920** |
| Interest on borrowings (350) and leases (60) | (410) | – | (410) |
| **Profit before taxation** | **1,510** | – | **1,510** |
| Taxation | (450) | – | (450) |
| **Profit for the year** | **1,060** | – | **1,060** |

**Checks:**
- 1,845 − 140 − 40 = 1,665.
- Profit before taxation and profit for the year equal the published figures.

**Narrative to publish:** profit on bank deposits and T-bills (140) and dividends (40) have moved from operating profit to investing. The share of profit of the associate (75) is now presented in investing, before finance costs.

### Step 4: Quarters

Restate Q1, Q2 and Q3 FY2027 with the same mapping. Make sure Q1 + Q2 = H1 and H1 + Q3 = nine months.

**Worked procedure for Q1 FY2027 (quarter to 30 September 2026):**

1. Save a new copy of the workbook named `..._Q1FY2027.xlsx`, and set the period label in **Inputs**.
2. Paste the Q1 trial-balance amounts into **TB_Input**. The FY2026 example amounts are replaced; the mapping stays.
3. Enter Q1 cash interest paid, cash interest received and dividends received in **Inputs**.
4. Confirm that **Checks** shows OK, and that the IAS 1 operating profit in **Reconciliation** equals the published Q1 figure.
5. File the **Reconciliation** sheet. It becomes the comparative reconciliation in the Q1 FY2028 report.
6. Repeat for H1 (year-to-date to 31 December 2026) and nine months (to 31 March 2027). To get the stand-alone quarter, deduct the earlier copy.

### Step 5: Sign-off

1. The **preparer** confirms that the Checks sheet shows OK.
2. The **reviewer** confirms the mapping and its consistency across quarters.
3. The **FR Manager** signs off before the file goes to the auditors.

---

## Part 4: The new notes

### Note A: Expenses by nature

Saher presents expenses by function, so one note must show five natures and the function lines that contain them. The workbook's **Nature_Note** sheet builds this from the nature tags.

| Nature | FY2026 | Where included |
|---|---:|---|
| Depreciation and amortisation | 300 | Distribution, administration, cost of sales (split **[A]**) |
| Employee benefits | from payroll | All functions |
| Impairment losses (IAS 36) | nil | – |
| Inventory write-downs | 45 | Cost of sales |

**Agree** the following:
- D&A (300) to the asset registers. It is the same figure used for EBITDA.
- Employee benefits to payroll, gratuity and provident fund records.
- Write-downs to the inventory provision movement.

### Note B: MPM, adjusted profit after tax

Adjusted profit after tax is used publicly, so it is a **management-defined performance measure (MPM)** and needs one note.

1. **Description:** "Profit for the year excluding gains or losses on disposal of delivery vehicles, net of tax."
2. **Why useful:** disposal gains depend on fleet-replacement timing, not on trading.
3. **Reconciliation:**

   | | FY2026 |
   |---|---:|
   | Profit for the year | 1,060 |
   | Less: gain on disposal of delivery vehicles | (30) |
   | Add back: tax effect | 12 |
   | **Adjusted profit after tax** | **1,042** |

4. **Tax effect:** use the **statutory rate**.
   - **Rate by year:** 39% for FY2026 (29% plus 10% super tax). From FY2027, use **37%** (super tax of 8% under the Finance Act 2026).
   - **Why not the effective rate of about 30% (450 ÷ 1,510)?** IFRS 18 allows the statutory rate, a reasonable allocation, or a more appropriate method. The vehicle gain is ordinary business income. Saher's effective rate is pulled down by dividends taxed at a final rate and by the associate share, which is already after tax.
   - **Tax written-down value:** Tax confirms whether the tax gain, based on tax written-down value, differs materially from the accounting gain.
5. **Non-controlling interests:** not applicable.
6. **Changes:** disclose any change in definition, with the reason, and restate comparatives.
7. **Adjusted EPS:** if presented, it must use this MPM.

**EBITDA is not an MPM** under Option A (operating profit before depreciation, amortisation and impairments). Inventory write-downs are **not** impairments and are **not** added back.

### Note C: Accounting policy on presentation

State that:
- Saher has no specified main business activity;
- income from cash, deposits, T-bills, dividends and the associate is classified in investing;
- interest on borrowings, and the interest element of other liabilities, is classified in financing;
- expenses are presented by function.

### Note D: Other operating income and expenses

Disclose:
- **Other operating income** (130): scrap sales 100 and vehicle gain 30;
- **Other operating expenses** (95): WPPF/WWF 70 and exchange loss 25.

### Note E: Transition (first year only)

State that IFRS 18 has been applied retrospectively. Include the Step 3 reconciliation and narrative. Each FY2028 interim report repeats this for its comparative period.

### Balance sheet, "other" labels and the opening balance sheet

- The same **aggregation principles** apply to every statement and note. Group items only where they share characteristics. For example, do not combine T-bills with trade deposits.
- Use "**other**" only where no clearer label exists, and disclose what it contains. Review "other receivables" and "other payables" against this test.
- **Opening balance sheet.** If regrouping changes the balance sheet materially, a balance sheet at **1 July 2026** may be required. Assess this with the auditors by May 2027. If the changes are not material, none is needed.

---

## Part 5: Cash flow statement

| Item | Today [A] | IFRS 18 / amended IAS 7 |
|---|---|---|
| Starting point (indirect method) | Profit before taxation (1,510) | **Operating profit (1,665)** |
| Interest paid | Operating | **Financing** |
| Interest received | Operating | **Investing** |
| Dividends received (shares and associate) | Operating | **Investing** |
| Dividends paid; income tax paid | Financing; operating | No change |

**Steps:**

1. Start the reconciliation from **operating profit of 1,665**.
2. Remove adjustments for items now outside operating profit: finance costs, the associate, deposit profit and dividends.
3. Keep non-cash operating adjustments:
   - D&A (300);
   - vehicle gain (−30), with the proceeds shown in investing;
   - unrealised exchange differences;
   - WPPF/WWF provisions;
   - working capital.
4. Move the cash flows:
   - interest paid (**about 410 [A]**) to financing;
   - interest received (**about 140 [A]**) to investing;
   - dividends received (**40** plus any associate dividend **[A]**) to investing.
5. **Use cash amounts, not income.** T-bill income is often accrued or earned as a discount received at maturity, so cash received can differ from the 140 of income. The workbook's **Inputs** sheet holds the cash amounts separately.
6. **Check:** the net change in cash is identical to the IAS 1 statement.

| Effect on net cash from operating activities (FY2026) [A] | Amount |
|---|---:|
| Interest paid moved out | +410 |
| Interest received moved out | (140) |
| Dividends received moved out | (40) |
| **Net effect** | **+230** |

**Effect:** if all three flows sit in operating activities today, **net cash from operating activities rises by about 230** (+410 − 140 − 40) **[A]**. Treasury re-tests any cash-flow covenant.

---

## Part 6: EBITDA and covenant

**Reporting EBITDA (Option A)** = IFRS 18 operating profit 1,665 + D&A 300 + IAS 36 impairments (nil) = **1,965**. Today's figure is 2,145. The difference of 180 is bank and T-bill profit and dividends, which have moved to investing.

**Covenant EBITDA** follows the **loan agreement**, so it may differ from reporting EBITDA.

Keep these two measures apart:
- **Reporting EBITDA** is what Saher tells investors. Management defines it, subject to IFRS 18.
- **Covenant EBITDA** is what the bank tests. It is a legal definition, and IFRS 18 changes it only if the agreement refers to reported figures.

After FY2028 the two figures can legitimately differ. Treasury tracks both, and reconciles them in every compliance certificate.

| Loan agreement wording | Covenant EBITDA | Finance costs | Cover | Cushion above 4.0x |
|---|---:|---:|---:|---:|
| Today (IAS 1) | 2,145 | 410 | **5.23x** | 505 |
| Frozen GAAP | 2,145 | 410 | **5.23x** | 505 |
| Built up from PBT (PBT + finance costs + D&A − associate) | 2,145 | 410 | **5.23x** | 505 |
| "Reported operating profit + D&A" | 1,965 | 410 | **4.79x** | 325 |

**Treasury steps each quarter** (the workbook's **EBITDA_Covenant** sheet does the calculation once the basis is set in **Inputs**):

1. Apply the agreement's **definitions clause**, and any side letter, exactly as written.
2. If the agreement is frozen GAAP, keep an **IAS 1 shadow calculation**.
3. Check whether a build-up definition excludes the associate. If it does not, covenant EBITDA is 2,220.
4. Check whether "finance costs" would include any hidden interest found later.
5. Reconcile the compliance certificate to the financial statements, and file it for the auditors.

**Conclusion:** if covenant EBITDA follows reported operating profit, the cushion falls by about **36%** (from 505 to 325) with no change in trading. Saher stays compliant. The CFO's approach to the lender should remove the exposure.

---

## Part 7: Quarterly reports

From **Q1 FY2028**, each condensed interim report must do the following:

1. **Present the IFRS 18 headings and subtotals**: operating profit, profit before financing and income taxes, and profit for the period.
2. **Restate the comparative period**:

   | Report | Period end | Comparative restated |
   |---|---|---|
   | Q1 FY2028 | 30 Sep 2027 | Q1 FY2027 (to 30 Sep 2026) |
   | Half year FY2028 | 31 Dec 2027 | H1 FY2027 (to 31 Dec 2026) |
   | Q3 FY2028 | 31 Mar 2028 | Nine months FY2027 (to 31 Mar 2027), with quarterly figures where presented |
3. **Reconcile** each restated comparative period, in the Step 3 format.
4. **Include the MPM note**, with quarterly and year-to-date figures.
5. **Present the condensed cash flow statement** on the new basis.
6. **Update the accounting policy note.**

**Assurance:**

| Report | Assurance |
|---|---|
| Q1 and Q3 | Unaudited |
| Half year | Auditor-reviewed. The **31 December 2027** review is the first formal auditor check. |
| Annual | Audited |

**Directors' review, PSX announcements and investor slides** must use the same terms and figures:
- "**operating profit**" means the IFRS 18 subtotal only;
- "**EBITDA**" means Option A only;
- adjusted profit after tax uses the MPM definition.

Investor Relations explains that the restated operating profit is lower because of reclassification, not performance.

### Common mistakes

1. **Mapping published lines instead of accounts.** "Other income" mixes operating and investing items.
2. **Moving the vehicle gain out of operating profit.** IFRS 18 has no "unusual items" category.
3. **Adding inventory write-downs back in EBITDA.** They are not IAS 36 impairments.
4. **Leaving the associate after finance costs.** It belongs in investing, above finance costs.
5. **Treating the supplier exchange loss as financing.** It arises on a trade payable, so it is operating.
6. **Forgetting the comparative quarter.** Each interim report needs its own reconciliation.
7. **Using 2,145 as "EBITDA" in investor material.** That would create an undisclosed MPM.
8. **Changing a classification between quarters without approval** from the FR Manager and an explanation to the auditors.

---

## Part 8: Checklist

**Governance**
- [ ] Working group formed, reporting quarterly to the Board Audit Committee
- [ ] Auditors' written confirmation of S.R.O. 2444(I)/2025
- [ ] Fourth Schedule and PSX changes checked
- [ ] CFO decisions recorded
- [ ] "No main business activity" judgement agreed

**Mapping and systems**
- [ ] Every account mapped in TB_Input
- [ ] Other income and expenses split
- [ ] Hidden interest checked
- [ ] Nature tags in the ERP
- [ ] Mixed accounts split
- [ ] Parallel run done
- [ ] Checks sheet OK for every period

**Restatement and notes**
- [ ] Q1–Q3 and full-year FY2027 restated; year-to-date totals agree
- [ ] Profit before taxation and profit for the year agree to IAS 1
- [ ] Reconciliations and narratives prepared
- [ ] Nature note: D&A agrees to 300; WPPF treatment agreed
- [ ] MPM note and tax method agreed with Tax
- [ ] Policy, other operating items and transition notes prepared
- [ ] Balance sheet "other" lines reviewed; opening balance sheet need assessed
- [ ] FY2027 annual report discloses the expected impact

**Cash flow, EBITDA and covenant**
- [ ] Cash flow starts from operating profit; interest and dividends reclassified; net change in cash agrees
- [ ] Option A EBITDA calculated
- [ ] Covenant calculated per the agreement, including the associate and finance-cost definitions
- [ ] Cash-flow covenants re-tested
- [ ] Lender briefed; any amendment documented

**Reporting**
- [ ] Q1 FY2028 template complete
- [ ] Half-year review planned
- [ ] Investor material uses the audited terms

---

## Part 9: Glossary

| Term | Meaning at Saher |
|---|---|
| **Adjusted profit after tax** | Profit excluding vehicle disposal gains, net of tax. Saher's only MPM. FY2026: **1,042**. |
| **Associate** | Saher's 30% logistics holding. Its share of profit (75) is **investing**. |
| **Categories** | Operating, investing, financing, income taxes, discontinued operations. |
| **Covenant EBITDA** | EBITDA as defined in the loan agreement, tested at 4.0x finance costs. |
| **Financing category** | Interest on borrowings (350) and leases (60), plus the interest element of other liabilities. |
| **Frozen GAAP clause** | A loan clause that tests covenants under the standards in force at signing. |
| **Investing category** | Bank deposits and T-bills (140), dividends (40), associate (75). |
| **MPM** | Management-defined performance measure: an "adjusted" profit subtotal used publicly. It needs an audited note. |
| **Operating profit** | The IFRS 18 operating subtotal. FY2026: **1,665** (previously 1,845). |
| **Option A** | Reporting EBITDA = operating profit before depreciation, amortisation and impairments. FY2026: **1,965**. |
| **Profit before financing and income taxes** | Operating profit plus investing. FY2026: **1,920**. |
| **Specified main business activity** | An investing or lending core business. Saher has none. |
| **Transition reconciliation** | The line-by-line table from IAS 1 to IFRS 18 (Step 3). |
| **Workbook** | The trial-balance-driven Excel file that produces every table in this manual. |
