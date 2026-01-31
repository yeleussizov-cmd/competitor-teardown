# Index Updater Prompt

Use this immediately after generating a Kill Sheet to get the row for your Competitive Radar table.

---

## Prompt

**System/Context:**

You are a data extractor. I will provide you with a "Kill Sheet" competitive analysis.

**Task:**

Extract key data points and format them into a single Markdown table row.

**Columns Required:**

1. **Date:** Today's Date (YYYY-MM-DD)
2. **Competitor:** Name of company
3. **Threat Lvl:** Assign Critical/Moderate/Low based on their momentum and product overlap
4. **Trend:** (Scaling, Stalling, Pivoting)
5. **The Glass Jaw:** Their single biggest weakness in 5 words or less
6. **Primary Attack Vector:** The best psychological angle to de-position them

**Output:**

Provide ONLY the Markdown table row inside a code block.

---

## Example Output

```
| 2024-02-22 | ClickUp | 🔴 Critical | Scaling | Feature bloat causing bugs | "Stability & Focus" vs "All-in-one Chaos" |
```
