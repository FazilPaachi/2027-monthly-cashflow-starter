# Free-Plan Notion Formula 2.0 Snippets (2027 Finance & Habits)

Copy and paste directly into Notion **Formula** properties — zero paid widgets required.

## 1. Transactions — Auto Month Label (`Month`)
```notion
formatDate(prop("Date"), "MMM-YYYY")
```

## 2. Monthly Budget — % Used (`% Used`)
Set display format to **Percent** + **Show as: Bar**.
```notion
if(prop("Monthly Budget") == 0, 0, round((prop("Actual This Month") / prop("Monthly Budget")) * 1000) / 1000)
```

## 3. Monthly Budget — Status Badge (`Status`)
```notion
ifs(
  prop("Actual This Month") == 0, "No Spend",
  prop("Actual This Month") > prop("Monthly Budget"), "Over Budget",
  prop("Actual This Month") / prop("Monthly Budget") >= 0.85, "Watch (85%+)",
  "On Track"
)
```

## 4. Habit Tracker — Text Progress Bar (`Bar`)
```notion
repeat("█", round(min(1, prop("Annual %")) * 10)) + repeat("░", 10 - round(min(1, prop("Annual %")) * 10))
```

---

*Included inside the full [2027 Personal Finance & Goal OS (v1.0)](https://wondrous-kulfi-ba7dad.netlify.app) alongside the 5-tab `.xlsx` workbook, Apps Script enhancer, and 4 CSV databases.*
