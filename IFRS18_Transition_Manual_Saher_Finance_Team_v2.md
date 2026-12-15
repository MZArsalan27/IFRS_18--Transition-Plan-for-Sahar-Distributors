# IFRS 18 Transition Manual
## Step-by-step guide for the Finance Team, Saher Distributors Limited

**Version 2, 15 December 2026.** Amounts are in PKR million.
**Companion documents:**
- *IFRS 18: What it means for Saher's EBITDA, loan covenant and FY2027 plans* (CFO briefing paper, version 4). This manual uses the same figures, terms and decisions.
- **`IFRS18_Mapping_Reconciliation_Workbook_Saher.xlsx`**, the Excel workbook that performs the mapping, restatement, notes, EBITDA, covenant and cash-flow calculations from trial-balance input. Each period, staff paste new amounts and the workbook recalculates.

---

## How to use this manual

This manual tells the Finance team **what to do, in what order, and how to check it**. It is organised as follows:

| Part | Content | Who uses it most |
|---|---|---|
| 1 | What IFRS 18 changes, in one page | Everyone |
| 2 | Transition timetable | Financial Reporting Manager, CFO |
| 3 | Line-item mapping table | General Ledger and Reporting staff |
| 4 | Worked steps: restating the comparative year | Reporting staff |
| 5 | Worked steps: the new notes | Reporting staff, Tax |
| 6 | Cash flow statement changes | Reporting staff, Treasury |
| 7 | EBITDA and covenant calculation | Treasury, Financial Reporting |
| 8 | What changes in the quarterly reports | Reporting staff, Company Secretary |
| 9 | Checklist | Financial Reporting Manager |
| 10 | Glossary | Everyone |

New staff should start with the **Day-one quick start** below.

**Worked example.** The figures used throughout are Saher's **actual income statement for the year ended 30 June 2026 (FY2026)**. FY2026 is the closest complete year to the FY2027 comparative that must be restated. When FY2027 closes on 30 June 2027, **repeat every step with FY2027 figures**; the method does not change. Items marked **[A]** are assumptions that the team must replace with ledger data.

---

## Day-one quick start (for new and junior staff)

**What is happening.** From FY2028, Saher's income statement is presented under IFRS 18. Profit does not change, but lines move between new categories, and FY2027 must be restated.

**Your five tasks each quarter:**

1. **Paste the trial balance.** Open the workbook, go to **TB_Input**, and paste the period's income-statement amounts into column C. Income is positive and expenses are negative. Do not change the mapping columns.
2. **Map any new account.** If an account is new, add a row and choose its IAS 1 line, IFRS 18 line and nature tag from the drop-downs. If unsure, use the decision rules in Part 3.1 and ask your reviewer.
3. **Check.** Open **Checks**. Every line must show **OK**. If any shows CHECK, find the unmapped or mis-mapped account before going further.
4. **Collect the outputs:**
   - **PL_IFRS18**: the new statement;
   - **Reconciliation**: the transition table;
   - **Nature_Note**: expenses by nature;
   - **MPM**: adjusted profit after tax;
   - **EBITDA_Covenant**: EBITDA and covenant cover;
   - **Cash_Flow**: cash flow reclassifications.
5. **Hand over for review.** Send the workbook to the Financial Reporting Manager with any new mappings highlighted.

**Keep one copy of the workbook per period**, for example `..._Q1FY2027.xlsx`, as the audit trail. For year-to-date reports, paste the year-to-date trial balance. To get a single quarter, deduct the previous year-to-date copy. TB_Input has 20 spare rows for new accounts. If more are needed, insert rows **inside** the existing range so the formulas pick them up.

**Three rules to remember:**
- Bank/T-bill profit, dividends and the associate are **investing**, not operating.
- Vehicle disposal gains, scrap sales, WPPF/WWF and the supplier exchange loss stay **operating**.
- Interest on borrowings and leases is **financing**.

**Numbers you should recognise (FY2026):**

| Measure | Amount |
|---|---:|
| Operating profit | 1,665 (previously 1,845) |
| Profit before financing and income taxes | 1,920 |
| Profit for the year | 1,060 |
| EBITDA | 1,965 |
| Covenant cover | 4.79x |
| Adjusted profit after tax | 1,042 |

---

## Part 1: What IFRS 18 changes, in one page

1. **IFRS 18 replaces IAS 1.** In Pakistan, SECP S.R.O. 2444(I)/2025 makes it mandatory for annual periods beginning on or after 1 January 2027. For Saher, whose year ends on 30 June, the first IFRS 18 year is **FY2028 (1 July 2027 – 30 June 2028)**.
2. **The comparative year, FY2027, must be restated.** The first report affected is the **Q1 FY2028 interim to 30 September 2027**, which must show Q1 FY2027 restated.
3. **Profit does not change.** Recognition and measurement are untouched. Only presentation and disclosure change.
4. **Every income and expense line goes into one of five categories**:
   - **operating**;
   - **investing**;
   - **financing**;
   - **income taxes**;
   - **discontinued operations**.
5. **Three subtotals are required**:
   - **operating profit**;
   - **profit before financing and income taxes**;
   - **profit for the year**.
6. **"Operating profit" changes meaning.** On FY2026 figures it falls from **1,845 to 1,665**, because bank/T-bill profit (140) and dividends (40) move to investing.
7. **New audited notes are needed**:
   - expenses by nature;
   - management-defined performance measures (MPMs), which for Saher means **adjusted profit after tax**;
   - the transition reconciliation.
8. **The cash flow statement changes.** The indirect method starts from operating profit, interest paid moves to financing, and interest and dividends received move to investing.
9. **Three CFO decisions** (paper section 5.1) set the direction for this manual:
   - **Option A**: reporting EBITDA defined as operating profit before depreciation, amortisation and impairments;
   - an early approach to the lender;
   - adjusted profit after tax as the **only MPM**.

---

## Part 2: Transition timetable

| # | When | Task | Owner | Output |
|---|---|---|---|---|
| 1 | Jan 2027 | Kick-off. Form the working group (Financial Reporting, Treasury, Tax, IT, Investor Relations, Company Secretary). | CFO | Terms of reference |
| 2 | Jan 2027 | Ask the external auditors to confirm in writing the S.R.O. 2444(I)/2025 effective date, early-adoption status and any Fourth Schedule changes. | CFO | Auditor letter |
| 3 | Jan 2027 | CFO decisions: Option A EBITDA, MPM policy. Legal review of the loan agreement starts. | CFO / Legal | Decision memo |
| 4 | Feb 2027 | **General ledger mapping** (Part 3). Document the "no specified main business activity" judgement. | GL Accountant | Signed mapping file |
| 5 | Feb 2027 | **Covenant model** on FY2026 and FY2027 forecast figures (Part 7). Brief the lender. | Treasury | Covenant pack |
| 6 | Mar 2027 | **ERP changes**: add "IFRS 18 category" and "nature" attributes to the chart of accounts. Build report templates. | IT / Reporting | Tested templates |
| 7 | Apr 2027 | **Parallel run** at the Q3 FY2027 close (31 Mar 2027): produce IAS 1 and IFRS 18 statements side by side. | Reporting | Parallel pack |
| 8 | Apr–May 2027 | **Dry-run restatement** of Q1 (Sep 2026) and Q2 (Dec 2026) FY2027 (Parts 4–6). | Reporting | Draft reconciliations |
| 9 | May–Jun 2027 | Auditor walkthrough of the mapping, templates, MPM note and tax-effect method. | Financial Reporting Manager | Agreed templates |
| 10 | Jul–Aug 2027 | FY2027 year-end close **under IAS 1**. In parallel, restate full-year FY2027 and Q3 FY2027 under IFRS 18. | Reporting | Restated FY2027 |
| 11 | Sep 2027 | FY2027 annual report: disclose the expected impact of IFRS 18 as a standard issued but not yet effective. Pre-announce the change at the corporate briefing session. | Reporting / IR | Annual report note, IR slides |
| 12 | Oct 2027 | **First IFRS 18 interim report: Q1 FY2028 (to 30 Sep 2027)**, with restated Q1 FY2027 and reconciliation (Part 8). | Reporting | Q1 FY2028 report |
| 13 | Jan–Feb 2028 | Half-year to 31 Dec 2027: IFRS 18 condensed statements, **reviewed by the auditors**. | Reporting | Half-year report |
| 14 | Apr 2028 | Q3 FY2028 (to 31 Mar 2028). | Reporting | Q3 report |
| 15 | Jul–Oct 2028 | **First IFRS 18 annual report (FY2028)** with the full transition reconciliation for FY2027. | Reporting | Annual report |

**Deadlines for interim reports** follow existing Companies Act and PSX requirements. The Company Secretary should confirm the dates each year. The extra work (reconciliations and new notes) must fit inside the **same** deadlines, which is why the dry run in steps 7–9 matters.

---

## Part 3: Mapping each line item to its category

### 3.1 Decision rules (apply in this order)

1. **Is it income tax?** If yes, it goes in **income taxes**.
2. **Is it from a discontinued operation?** If yes, it goes in **discontinued operations**. Saher has none.
3. **Is it from an investment that earns a return on its own?** This covers cash, deposits, T-bills, listed shares, associates and investment property. If yes, it goes in **investing**.
4. **Is it from a borrowing?** This covers the term loan and running finance: all income and expenses go in **financing**. For other liabilities (leases, gratuity, provisions), **only the interest element** goes in **financing**.
5. **Everything else** goes in **operating**, including unusual or one-off items.

Saher's main business is distribution. It does **not** have a specified main business activity of investing or lending, so rules 3 and 4 apply in full. This judgement must be written down and agreed with the auditors.

### 3.2 Mapping table: FY2026 income statement

| Line item (IAS 1, as published) | FY2026 | What is inside | IFRS 18 category | New presentation | Action |
|---|---:|---|---|---|---|
| Revenue | 18,000 | Sales of packaged food and personal care products | Operating | Revenue | None |
| Cost of sales | (14,400) | Purchases, freight-in, warehouse costs, **inventory write-downs 45** | Operating | Cost of sales | Tag write-downs 45 for the nature note |
| Distribution costs | (1,350) | Delivery fleet, sales staff, **vehicle depreciation** | Operating | Distribution costs | Tag depreciation and employee benefits |
| Administrative expenses | (620) | Head office staff, rent, IT, **software amortisation** | Operating | Administrative expenses | Tag amortisation and employee benefits. Check rent for lease interest. |
| Other income: profit on bank deposits and T-bills | 140 | Return on cash and short-term investments | **Investing** | Investment income | **Move out of operating profit** |
| Other income: dividends from listed shares | 40 | Return on equity investments | **Investing** | Dividend income | **Move out of operating profit** |
| Other income: gain on disposal of delivery vehicles | 30 | Disposal of operating assets | Operating | Other operating income | Relabel; disclose in note |
| Other income: scrap sales | 100 | By-product of trading | Operating | Other operating income | Relabel; disclose in note |
| Other expenses: WPPF and WWF | (70) | Statutory profit-based charges | Operating | Other operating expenses | Ask the auditors whether WPPF is an employee benefit |
| Other expenses: exchange loss on foreign supplier payable | (25) | Arises from a trade payable | Operating | Other operating expenses | Confirm it is not on a borrowing |
| **Operating profit (today's label)** | **1,845** | | | **Operating profit: 1,665** | Recomputed |
| Finance costs: running finance and term loan | (350) | Borrowings | **Financing** | Interest on borrowings | None |
| Finance costs: lease liabilities | (60) | Interest on leases | **Financing** | Interest on lease liabilities | None |
| Share of profit of associate | 75 | 30% logistics holding, equity-accounted | **Investing** | Share of profit of associate | **Move above finance costs** |
| Taxation | (450) | Current and deferred tax | Income taxes | Income tax expense | None |
| **Profit for the year** | **1,060** | | | **1,060** | Unchanged |

### 3.3 How to map in the general ledger

1. Export the FY2026 trial balance with **every** income-statement account (not just the published lines).
2. Add two columns: **"IFRS 18 category"** and **"Nature tag"**. Nature tags are:
   - DEP (depreciation);
   - AMO (amortisation);
   - EMP (employee benefits);
   - IMP (impairment);
   - INV (inventory write-down);
   - NONE.
3. Assign each account a category using the decision rules in 3.1. **Never map at the level of the published line.** Lines such as "other income" contain items from different categories.
4. For accounts that mix categories, ask IT to **split the account** from 1 July 2027, or to add a **sub-ledger code** from now. An example is a single "bank charges and interest" account.
5. Look specifically for **hidden interest**:
   - unwinding of discount on provisions;
   - net interest on gratuity;
   - interest on lease liabilities booked inside rent.

   Each of these goes to financing. **None was visible in FY2026, but this must be confirmed [A].**
6. The Financial Reporting Manager reviews the mapping, and the auditors agree it (timetable step 9).
7. **Record the mapping in the workbook.** Enter each account once in **TB_Input**, with its IAS 1 line, IFRS 18 line and nature tag. The category column fills in automatically from **Mapping_Rules**. From then on, only the amounts change each period.

---

## Part 4: Worked steps for restating the comparative year

Follow these steps for the full year and for each quarter (Q1, Q2, Q3) of FY2027. The figures below are FY2026. **The workbook performs Steps 2–6 automatically** once the trial balance is pasted. The manual steps below explain what it does, so reviewers can check it.

### Step 1: Start from the published IAS 1 income statement

Take the signed IAS 1 statement and agree it to the trial balance. **Check:** operating profit 1,845; profit before taxation 1,510; profit for the year 1,060.

### Step 2: Split the mixed lines

Today, "other income" of 310 and "other expenses" of 95 each contain several items:

| | Amount | Category |
|---|---:|---|
| Bank deposits and T-bills | 140 | Investing |
| Dividends | 40 | Investing |
| Vehicle disposal gain | 30 | Operating |
| Scrap sales | 100 | Operating |
| **Other income total** | **310** | |
| WPPF/WWF | (70) | Operating |
| Exchange loss on supplier payable | (25) | Operating |
| **Other expenses total** | **(95)** | |

### Step 3: Compute operating profit

| | Amount |
|---|---:|
| Revenue | 18,000 |
| Cost of sales | (14,400) |
| Distribution costs | (1,350) |
| Administrative expenses | (620) |
| Other operating income (100 + 30) | 130 |
| Other operating expenses (70 + 25) | (95) |
| **Operating profit** | **1,665** |

**Check:** 1,845 − 140 − 40 = 1,665. ✓

### Step 4: Compute profit before financing and income taxes

| | Amount |
|---|---:|
| Operating profit | 1,665 |
| Profit on bank deposits and T-bills | 140 |
| Dividends from listed shares | 40 |
| Share of profit of associate | 75 |
| **Profit before financing and income taxes** | **1,920** |

### Step 5: Financing and tax

| | Amount |
|---|---:|
| Profit before financing and income taxes | 1,920 |
| Interest on running finance and term loan | (350) |
| Interest on lease liabilities | (60) |
| **Profit before taxation** | **1,510** |
| Taxation | (450) |
| **Profit for the year** | **1,060** |

**Check:** profit before taxation and profit for the year **must equal** the published figures. If they do not, an item has been dropped or double-counted.

### Step 6: Prepare the transition reconciliation

This is the line-by-line reconciliation that must be published for the comparative year. It is the same as the appendix to the CFO paper.

| Line item | IAS 1 (as published) | Reclassification | IFRS 18 |
|---|---:|---:|---:|
| Revenue | 18,000 | – | 18,000 |
| Cost of sales | (14,400) | – | (14,400) |
| Distribution costs | (1,350) | – | (1,350) |
| Administrative expenses | (620) | – | (620) |
| Other income / Other operating income | 310 | (180) | 130 |
| Other expenses / Other operating expenses | (95) | – | (95) |
| **Operating profit** | **1,845** | **(180)** | **1,665** |
| Profit on bank deposits and T-bills | – | 140 | 140 |
| Dividends from listed shares | – | 40 | 40 |
| Share of profit of associate | 75 | (position only) | 75 |
| **Profit before financing and income taxes** | – | | **1,920** |
| Finance costs (interest on borrowings 350; leases 60) | (410) | – | (410) |
| **Profit before taxation** | **1,510** | – | **1,510** |
| Taxation | (450) | – | (450) |
| **Profit for the year** | **1,060** | – | **1,060** |

Add a short narrative explaining each reclassification:
- Profit on bank deposits and T-bills (140) and dividends (40) have moved from operating profit to the investing category.
- The share of profit of the associate (75) is now presented in the investing category, before finance costs.

### Step 7: Repeat for each quarter

Restate **Q1, Q2 and Q3 FY2027** using the same mapping. Keep a separate working file per quarter. Make sure **the year-to-date figures add up**: Q1 + Q2 = H1, and H1 + Q3 = nine months.

### Step 8: Review and sign-off

- **Preparer:** run the arithmetic checks in Steps 3–5.
- **Reviewer:** check each reclassification against the mapping table, and check that no item has changed category between quarters.
- **Financial Reporting Manager:** sign off before the file goes to the auditors.

---

## Part 5: Worked steps for the new notes

### Note A: Expenses by nature (for a by-function presenter)

**Purpose:** Saher presents expenses by function (cost of sales, distribution, administration). IFRS 18 therefore requires one note showing five specified natures and the function lines in which they are included.

**Steps:**
1. From the mapped trial balance, total each nature tag by function line.
2. Agree depreciation plus amortisation to the fixed-asset and intangible registers, and to the **D&A of 300** used for EBITDA.
3. Agree employee benefits to payroll, gratuity and provident fund records.
4. Agree inventory write-downs (45) to the inventory provision movement.
5. Record "nil" for impairment if there is none, and confirm this with the asset review.

**Template (FY2026):**

| Nature | Cost of sales | Distribution | Administration | Total |
|---|---:|---:|---:|---:|
| Depreciation (PPE and right-of-use) | [A] | [A] | [A] | part of 300 |
| Amortisation (software) | – | – | [A] | part of 300 |
| **Depreciation and amortisation** | | | | **300** |
| Employee benefits | [payroll] | [payroll] | [payroll] | [payroll] |
| Impairment losses | – | – | – | nil |
| Inventory write-downs | 45 | – | – | 45 |

**WPPF:** WPPF is a statutory profit-sharing scheme for workers. Ask the auditors whether it should be included in employee benefits. Record the conclusion.

### Note B: Management-defined performance measure: adjusted profit after tax

**Purpose:** adjusted profit after tax is used in public communications, so it is an MPM and must be disclosed in **one note**.

**Steps:**
1. **Description:** "Adjusted profit after tax is profit for the year excluding gains or losses on the disposal of delivery vehicles, net of tax."
2. **Why it is useful:** vehicle disposal gains depend on fleet replacement timing, not on trading. Excluding them helps users assess underlying earnings.
3. **Reconciliation** to profit for the year:

| | FY2026 |
|---|---:|
| Profit for the year | 1,060 |
| Less: gain on disposal of delivery vehicles | (30) |
| Add back: tax effect of the adjustment | 12 |
| **Adjusted profit after tax** | **1,042** |

4. **Tax effect method:** apply the statutory rate to the adjustment. For FY2026 this is **39%** (corporate tax of 29% plus super tax of 10%), so 30 × 39% = 11.7, rounded to 12. For FY2027 and later, use **37%** (29% plus super tax of 8% under the Finance Act 2026).
   - **Why not the effective rate of about 30% (450 ÷ 1,510)?** IFRS 18 allows the statutory rate, a reasonable pro-rata allocation, or another more appropriate method. The vehicle gain is ordinary business income taxed at the full rate. Saher's effective rate is pulled down by items unrelated to the gain: dividends taxed under the final tax regime, and the associate share, which is already after tax. Applying it would understate the tax on the gain.
   - The workbook's **MPM** sheet shows both rates and takes the statutory rate from **Inputs**.
   - Tax must confirm whether the **tax gain**, which is based on the vehicles' tax written-down value, differs materially from the accounting gain.
   - The method must be stated in the note and applied consistently.
5. **Non-controlling interests:** not applicable, because Saher has no subsidiaries with minority holders.
6. **Changes:** if the definition ever changes, disclose the change, the reason and restated comparatives.
7. **Adjusted EPS:** if presented, it must use adjusted profit after tax as the numerator.

**EBITDA is not in this note** if Option A is adopted. Option A defines EBITDA as operating profit before depreciation, amortisation and impairments, which IFRS 18 exempts from the MPM rules. Inventory write-downs are not impairments and are **not** added back.

### Note C: Material accounting policy: presentation

Add the following to the accounting policies:
- Saher has **no specified main business activity**.
- Income from cash, deposits, T-bills, dividends and the associate is classified in investing.
- Interest on borrowings and the interest element of other liabilities is classified in financing.
- Expenses are presented **by function**.

### Note D: Other operating income and expenses

Replace the "other income" and "other expenses" labels with **"Other operating income"** (scrap sales 100, vehicle disposal gain 30) and **"Other operating expenses"** (WPPF/WWF 70, exchange loss 25). Disclose the breakdown in a note. IFRS 18 allows "other" labels only where no more informative label exists.

### Note E: Transition note (first year only)

Include:
- a statement that IFRS 18 has been applied retrospectively;
- the reconciliation from Part 4, Step 6;
- a short narrative for each reclassification.

The same reconciliation is required in each FY2028 interim report for its comparative period (Part 8).

### Balance sheet, "other" labels and the opening balance sheet

IFRS 18 carries over most of IAS 1's balance sheet requirements. The same **aggregation and disaggregation principles** now apply to every statement and note:

- **Group items only where they share characteristics.** For example, Saher should not combine T-bills (investments) with trade deposits in one "other receivables" line.
- **Avoid "other" labels where a clearer label exists.** Where "other" is used, disclose what is in it. Review "other receivables", "other payables" and "other income" balances against this test.
- **An opening balance sheet may be needed.** If applying the new principles changes the balance sheet lines materially (for example, splitting or regrouping receivables), an IAS 8 retrospective reclassification may require a balance sheet at the **start of the comparative period (1 July 2026)**. Assess this with the auditors by May 2027. If the reclassifications are not material, no third balance sheet is needed.

---

## Part 6: Cash flow statement changes

### 6.1 What changes

| Item | Saher practice today (confirm) | IFRS 18 / amended IAS 7 |
|---|---|---|
| Starting point (indirect method) | Profit before taxation (1,510) | **Operating profit (1,665)** |
| Interest paid | Operating activities [A] | **Financing activities** |
| Interest received (deposits, T-bills) | Operating activities [A] | **Investing activities** |
| Dividends received (listed shares, associate) | Operating activities [A] | **Investing activities** |
| Dividends paid | Financing activities | Financing activities (no change) |
| Income tax paid | Operating activities | Operating activities (no change) |

### 6.2 Worked steps

1. **Start** the reconciliation from **operating profit of 1,665**, not profit before taxation.
2. **Remove adjustments** that are no longer needed because the items are already outside operating profit:
   - finance costs;
   - share of profit of associate;
   - profit on deposits;
   - dividend income.
3. **Keep** non-cash operating adjustments:
   - depreciation and amortisation (300);
   - gain on disposal of vehicles (−30), with the disposal proceeds shown in investing;
   - unrealised exchange differences on the supplier payable;
   - working-capital movements;
   - WPPF/WWF provisions.
4. **Move cash flows:**
   - interest paid (**about 410 [A]**) to financing;
   - interest received (**about 140 [A]**) to investing;
   - dividends received (**40**, plus any dividend from the associate [A]) to investing.
5. **Check:** the net change in cash must be **identical** to the IAS 1 statement. Only the split between activities changes.
6. **Use cash amounts, not income.** Take interest received from the cash book. T-bill income is often **accrued or earned as a discount** that is received only at maturity, so cash received in a period can differ from the 140 of income recognised. The same applies to accrued interest payable. The workbook's **Inputs** sheet holds these cash amounts separately for this reason.

### 6.3 Effect on headline numbers (FY2026, assuming cash equals the income statement amounts [A])

| | Effect on net cash from operating activities |
|---|---:|
| Interest paid moved out of operating | +410 |
| Interest received moved out of operating | (140) |
| Dividends received moved out of operating | (40) |
| **Net effect** | **+230** |

Treasury should re-test any **debt-service or cash-flow covenant**, and any KPI built on "net cash from operating activities".

---

## Part 7: EBITDA and covenant calculation

### 7.1 Two different EBITDAs

| | Reporting EBITDA | Covenant EBITDA |
|---|---|---|
| Defined by | Saher's management (Option A) | The loan agreement |
| FY2026 figure | 1,965 | Depends on wording (see 7.3) |
| Calculated by | Financial Reporting | Treasury |

### 7.2 Reporting EBITDA (Option A)

| | FY2026 |
|---|---:|
| Operating profit (IFRS 18) | 1,665 |
| Add: depreciation and amortisation | 300 |
| Add: impairments (IAS 36) | nil |
| **Reporting EBITDA** | **1,965** |

Today's EBITDA was **2,145** (1,845 + 300). The difference of **180** is the bank/T-bill profit and dividends now in investing.

### 7.3 Covenant test (minimum 4.0x finance costs)

| Loan agreement wording | Covenant EBITDA | Finance costs | Cover | Cushion |
|---|---:|---:|---:|---:|
| Today (IAS 1) | 2,145 | 410 | **5.23x** | 505 |
| Frozen GAAP | 2,145 | 410 | **5.23x** | 505 |
| Built up from PBT (PBT + finance costs + D&A − associate) | 2,145 | 410 | **5.23x** | 505 |
| "Reported operating profit + D&A" | 1,965 | 410 | **4.79x** | 325 |

**Steps for Treasury each quarter** (the workbook's **EBITDA_Covenant** sheet performs the calculation once the basis is set in **Inputs**):
1. Read the **definitions clause** of the loan agreement, and any side letter agreed with the lender.
2. Calculate covenant EBITDA **exactly** as defined. Where the agreement is frozen GAAP, keep an IAS 1 shadow calculation.
3. Check whether a build-up definition **excludes the associate**. If it does not, covenant EBITDA would be 2,220.
4. Use the "finance costs" definition in the agreement. If interest on gratuity or provisions is later found and moved to financing, check whether the definition includes it.
5. Prepare the compliance certificate with a **reconciliation to the financial statements**. Keep it on file for the auditors.

**Conclusion:** if covenant EBITDA follows reported operating profit, the cushion falls by about 36% (from 505 to 325) with no change in trading. Saher remains compliant, but the CFO's lender approach (paper section 5.1) should remove this exposure.

---

## Part 8: What changes in the quarterly reports

### 8.1 First-year requirements (Q1, half year and Q3 FY2028)

Each condensed interim report from **Q1 FY2028 (to 30 September 2027)** must:

1. **Present the IFRS 18 headings and required subtotals** in the condensed income statement: operating profit, profit before financing and income taxes, and profit for the period. They must match the format planned for the annual report.
2. **Restate the comparative period**:

   | Report | Comparative period restated |
   |---|---|
   | Q1 FY2028 | Q1 FY2027 (to 30 Sep 2026) |
   | Half year FY2028 | Half year FY2027 (to 31 Dec 2026), with the second-quarter figures where presented |
   | Q3 FY2028 | Nine months FY2027 (to 31 Mar 2027), with the third-quarter figures where presented |

3. **Include a reconciliation** for each restated comparative period, in the same format as Part 4, Step 6.
4. **Include the MPM note** for adjusted profit after tax (Part 5, Note B), with quarterly and year-to-date figures.
5. **Present the condensed cash flow statement** on the new basis (Part 6).
6. **Update the accounting policy note**, stating that IFRS 18 has been adopted and that comparatives are restated.

### 8.2 Assurance level

| Report | Assurance |
|---|---|
| Q1 and Q3 | Unaudited |
| Half year | Reviewed by the external auditors |
| Annual | Audited |

The half-year review at **31 December 2027** is the first time the auditors formally examine the IFRS 18 presentation. Agree the templates with them beforehand (timetable step 9).

### 8.3 Directors' review and announcements

- The directors' review, PSX announcements and investor presentations must use the **same terms and figures** as the financial statements.
- Use "**operating profit**" only for the IFRS 18 subtotal, and "**EBITDA**" only as defined under Option A.
- When quoting adjusted profit after tax, use the MPM definition and figure.
- **Investor Relations** should explain that restated operating profit is lower than previously published because of reclassification, not performance.

### 8.4 Common mistakes to avoid

1. **Mapping at the level of the published line instead of the account.** "Other income" contains both operating and investing items. If it is mapped as one line, operating profit will be wrong.
2. **Moving the vehicle disposal gain out of operating profit.** IFRS 18 has no "unusual items" category. Gains on disposing of operating assets stay in operating, even though the gain is excluded from adjusted profit after tax.
3. **Adding inventory write-downs back in EBITDA.** Option A adds back only depreciation, amortisation and IAS 36 impairments. Inventory write-downs (45) are part of trading performance.
4. **Leaving the associate after finance costs.** Under IFRS 18 the share of profit of the associate sits in investing, above finance costs and within profit before financing and income taxes.
5. **Treating the exchange loss as financing.** The exchange loss of 25 arises on a trade payable to a supplier, so it is operating. Only exchange differences on borrowings go in financing.
6. **Forgetting the comparative quarter.** Each first-year interim report needs its own restated comparative period and reconciliation, not just the annual figures.
7. **Inconsistent wording outside the financial statements.** If an investor presentation calls 2,145 "EBITDA" after the change, it becomes an undisclosed MPM. Use the audited figures and definitions everywhere.
8. **Changing a judgement between quarters without documenting it.** Classification must be consistent across all periods. Any change must be approved by the Financial Reporting Manager and explained to the auditors.

---

## Part 9: Checklist

### A. Governance and confirmations
- [ ] Working group formed, with reporting to the Board Audit Committee each quarter
- [ ] Auditors' written confirmation of the S.R.O. 2444(I)/2025 effective date and early-adoption status
- [ ] Fourth Schedule or PSX changes checked with the Company Secretary
- [ ] CFO decisions recorded: Option A EBITDA, MPM policy, lender approach
- [ ] "No specified main business activity" judgement documented and agreed with the auditors

### B. Mapping and systems
- [ ] Every income-statement account mapped to a category (Part 3) and entered in the workbook's TB_Input sheet
- [ ] Workbook Checks sheet shows OK for every period
- [ ] "Other income" and "other expenses" split by source
- [ ] Hidden interest checked: gratuity, provisions, rent
- [ ] Nature tags (DEP, AMO, EMP, IMP, INV) added in the ERP
- [ ] Mixed accounts split, or sub-ledger codes added
- [ ] IFRS 18 income statement, cash flow, MPM and nature-note templates built and tested
- [ ] Parallel run completed at the Q3 FY2027 close

### C. Restatement
- [ ] Q1, Q2 and Q3 FY2027 restated, and year-to-date totals agree
- [ ] Full-year FY2027 restated after the 30 June 2027 close
- [ ] Profit before taxation and profit for the year agree to the published IAS 1 figures
- [ ] Reconciliation tables and narratives prepared for each comparative period

### D. Notes
- [ ] Expenses-by-nature note; D&A agrees to the 300 used in EBITDA
- [ ] WPPF treatment agreed with the auditors
- [ ] MPM note for adjusted profit after tax, with tax-effect method agreed with Tax
- [ ] Accounting policy note on presentation
- [ ] Other operating income and expenses note
- [ ] Transition note
- [ ] Balance sheet "other" lines reviewed; opening balance sheet need (1 July 2026) assessed with the auditors
- [ ] FY2027 annual report disclosure of the expected IFRS 18 impact

### E. Cash flow
- [ ] Starting point changed to operating profit
- [ ] Interest paid moved to financing; interest and dividends received moved to investing
- [ ] Net change in cash agrees to the IAS 1 version

### F. EBITDA and covenant
- [ ] Reporting EBITDA calculated on Option A
- [ ] Covenant EBITDA calculated per the loan agreement, including the associate and finance-cost definitions
- [ ] Shadow IAS 1 calculation kept if the agreement is frozen GAAP
- [ ] Cash-flow covenants re-tested
- [ ] Lender briefed and any amendment or side letter documented

### G. Quarterly reports and communication
- [ ] Q1 FY2028 template includes the new headings, subtotals, reconciliation and MPM note
- [ ] Half-year review planned with the auditors
- [ ] Directors' review and PSX announcements use the audited terms
- [ ] Corporate briefing session slides explain the restatement

---

## Part 10: Glossary

| Term | Meaning at Saher |
|---|---|
| **Adjusted profit after tax** | Profit for the year excluding gains or losses on the disposal of delivery vehicles, net of tax. Saher's only MPM. FY2026: **1,042**. |
| **Associate** | Saher's 30% equity-accounted holding in a logistics company. Its share of profit (75) goes in the **investing** category. |
| **Categories** | The five boxes each income and expense line is placed in: operating, investing, financing, income taxes, discontinued operations. |
| **Covenant EBITDA** | EBITDA as defined in the term-loan agreement, used to test the 4.0x covenant. It may differ from reporting EBITDA. |
| **Expenses by nature note** | The note required because Saher presents expenses by function. It shows depreciation, amortisation, employee benefits, impairments and inventory write-downs. |
| **Financing category** | Interest on borrowings (350), interest on lease liabilities (60), and the interest element of any other liabilities. |
| **Frozen GAAP clause** | A loan clause stating that covenants are tested under the accounting standards in force when the loan was signed. Later changes in standards, such as IFRS 18, then cannot by themselves cause a breach. |
| **Investing category** | Income from cash, deposits and T-bills (140), dividends (40) and the associate (75). |
| **MPM (management-defined performance measure)** | An "adjusted" profit subtotal that management uses in public communications. It must be explained and reconciled in an audited note. |
| **Operating category** | The default category: revenue, cost of sales, distribution, administration, scrap sales, vehicle gains, WPPF/WWF and exchange differences on trade balances. |
| **Operating profit** | The IFRS 18 subtotal of the operating category. FY2026: **1,665** (previously 1,845). |
| **Option A** | The CFO's chosen definition of reporting EBITDA: operating profit before depreciation, amortisation and impairments. FY2026: **1,965**. It is not an MPM. |
| **Profit before financing and income taxes** | Operating profit plus the investing category. FY2026: **1,920**. |
| **Specified main business activity** | Applies to entities whose core business is investing or lending. Saher has none, so its investment income goes in investing, not operating. |
| **Workbook** | `IFRS18_Mapping_Reconciliation_Workbook_Saher.xlsx`: the trial-balance-driven Excel file that produces every table in this manual. |
| **Transition reconciliation** | The table reconciling each restated line to the amounts published under IAS 1. It is required in the first annual report and in each first-year interim report. |
