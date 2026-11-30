<p align="center"><img src="banner.png" alt="Vouch QA Portfolio" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Manual%20Testing-E75480" alt="Manual Testing">
<img src="https://img.shields.io/badge/Jira-E75480" alt="Jira">
<img src="https://img.shields.io/badge/Postman-E75480" alt="Postman">
<img src="https://img.shields.io/badge/JMeter-E75480" alt="JMeter">
</p>

# Vouch - QA Portfolio

This is my QA work on Vouch, the freelance platform my team built. I tested the flows end to end, and I pushed hardest on the WorkShield safety checker, because that is the one feature users have to be able to trust.

## What this portfolio shows
- A test plan covering scope, approach, entry/exit criteria and risks
- 26 documented test cases using equivalence partitioning, boundary value analysis and error guessing
- 5 defect reports written in a standard format (severity, priority, steps to reproduce, expected vs actual)
- An execution report for the documented test cycle
- A Postman collection with basic API checks for auth, jobs, applications and the WorkShield checker

## Testing summary (documented cycle)
| Total cases | Passed | Failed | Blocked | Pass rate |
|---|---|---|---|---|
| 26 | 23 | 3 | 0 | 88% |

Failed cases are linked to open defects in Bug_Reports.xlsx. Fixed defects were retested and closed.

## Tools used
Jira (defect tracking), Postman (API checks), Apache JMeter (basic performance checks), browser developer tools, Excel / Google Sheets (test documentation).

## Note
Execution results document one test cycle. Before presenting this portfolio, re-run the cases on the current build and update the execution report and defect statuses to match what you find.
