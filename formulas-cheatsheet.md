# Copy-Paste Formulas — Google Sheets & Excel (Zero XLOOKUP Needed)

All formulas below work cleanly in **Google Sheets** and **Microsoft Excel** (no paid add-ons required). Assumes your imported starter ledger lives on a tab named `Transactions` with headers in Row 1 and data in Rows `2:501` (`A=Date`, `B=Description`, `C=Category`, `D=Type`, `E=Amount`, `F=Payment Mode`, `G=Month`).

## 1. Auto Month Label (`G2`, drag down)
```excel
=IF(A2="","",TEXT(A2,"mmm-yyyy"))
```

## 2. Core Cashflow KPIs
- **Total Income:**
  ```excel
  =SUMIFS(Transactions!$E$2:$E$501,Transactions!$D$2:$D$501,"Income")
  ```
- **Total Expenses:**
  ```excel
  =SUMIFS(Transactions!$E$2:$E$501,Transactions!$D$2:$D$501,"Expense")
  ```
- **Total Savings / Investments:**
  ```excel
  =SUMIFS(Transactions!$E$2:$E$501,Transactions!$D$2:$D$501,"Savings")
  ```
- **Net Cashflow (`Income - Expenses`):**
  ```excel
  =SUMIFS(Transactions!$E$2:$E$501,Transactions!$D$2:$D$501,"Income")-SUMIFS(Transactions!$E$2:$E$501,Transactions!$D$2:$D$501,"Expense")
  ```
- **Savings Rate %** (replace `B2` with Total Savings cell, `B1` with Total Income cell):
  ```excel
  =IFERROR(B2/B1,0)
  ```

## 3. Dynamic "All 2027" vs Single-Month Filter
Put a dropdown in `C3` with values `All 2027`, `Jan-2027`, `Feb-2027`, ... `Dec-2027`.
- **Active Months Multiplier (`E3`):**
  ```excel
  =IF(C3="All 2027",12,1)
  ```
- **Actual Spend for Category in `A7`:**
  ```excel
  =IF($C$3="All 2027",SUMIFS(Transactions!$E$2:$E$501,Transactions!$C$2:$C$501,A7,Transactions!$D$2:$D$501,"Expense"),SUMIFS(Transactions!$E$2:$E$501,Transactions!$C$2:$C$501,A7,Transactions!$D$2:$D$501,"Expense",Transactions!$G$2:$G$501,$C$3))
  ```

## 4. Budget Status Flag (`D7 = Actual`, `C7 = Active Budget`)
```excel
=IF(D7=0,"No Spend",IF(D7>C7,"Over Budget",IF(IFERROR(D7/C7,0)>=0.85,"Watch (85%+)","On Track")))
```

## 5. Cross-Platform Progress Bar (Works in Both Excel & Google Sheets)
```excel
=REPT("█",MIN(10,ROUND(IFERROR(D7/C7,0)*10,0)))&REPT("░",MAX(0,10-MIN(10,ROUND(IFERROR(D7/C7,0)*10,0))))
```

---

*Want all 5 tabs, 8 dropdowns, conditional formatting, native column chart, Apps Script `SPARKLINE()` upgrade, and the Notion OS pack already built? Check out the [2027 Personal Finance & Goal OS (v1.0)](https://wondrous-kulfi-ba7dad.netlify.app).*
