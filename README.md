# Vouch — QA Portfolio

Vouch is the freelance platform my team built for a hackathon, and this repo is my testing work on it. I tested the main flows end to end, but the part I pushed on hardest was WorkShield, the job safety checker. That is the one feature users have to trust, so it got the most cases, including scam posts written to try to slip past it.

## What's in here

- **Test_Plan** — scope, approach, entry and exit criteria, risks
- **Test_Cases.xlsx** — 26 cases covering signup, job posting, applying, the Workroom, and WorkShield
- **Bug_Reports.xlsx** — 5 defects, each with severity, priority, and steps to reproduce
- **Test_Execution_Report.xlsx** — the results of the documented test cycle
- **Postman_Collection.json** — basic API checks for auth, jobs, applications, and the WorkShield checker

## How the cycle went

26 cases run: 23 passed, 3 failed, none blocked. The failures are logged as defects in the bug report file, and fixed defects were retested before closing.

## Tools

Jira for defect tracking, Postman for API checks, JMeter for basic performance checks, and Excel for the test documentation.
