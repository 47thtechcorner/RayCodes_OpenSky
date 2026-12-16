# Visual Bug Detective — QA Audit Report

| Issue ID | Severity | Visual Evidence | Observed Value | Expected Value | Suggested Fix |
| :--- | :--- | :--- | :--- | :--- | :--- |
| QA-01 | **Critical** | `Average Order Value` card | `$900` | `$200` (`$84,000 / 420`) | Fix backend AOV divisor to use `Completed Orders` |
| QA-02 | **High** | `Conversion Rate` card (red alert) | `0.2%` | `2.0% – 4.0%` baseline | Investigate checkout funnel drop-off and tracking tag |
| QA-03 | **Medium** | Dashboard missing trend context | No period comparison | QoQ delta badge | Add period-over-period percentage indicator |

