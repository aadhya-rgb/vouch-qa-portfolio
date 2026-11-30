# Test Plan - Vouch

## 1. Introduction
This test plan describes the manual testing of Vouch. Vouch helps first-time freelancers find safe first jobs, check job posts for scams, keep protected work records, and build a portable work passport. Testing focused on the end-to-end workflows where the four parts interact: registration, job posting, applications, the WorkShield safety checker, Workroom records, and the WorkPassport.

## 2. Scope
### In scope
- Authentication (registration, login, validation, duplicate accounts)
- WorkPassport profile and work-sample uploads
- Job posting, search and filtering
- Job applications, including duplicate-application handling
- WorkShield job-safety checker (positive and negative posts)
- Workroom work records and completed-work proof
- Nepali-to-English proposal draft generation, including exact preservation of numbers
- Session and access control
### Out of scope
- Automation testing (planned as future work)
- Load testing beyond basic JMeter checks
- Testing on iOS / other platforms not listed under Environment

## 3. Test Approach
- Manual functional testing based on the requirements and user flows
- Test design techniques: equivalence partitioning, boundary value analysis, error guessing
- Positive and negative test cases for every major flow
- Defect reporting with severity, priority, steps to reproduce, expected vs actual results
- Regression: re-running the failed and fixed cases after each fix

## 4. Entry and Exit Criteria
Entry: build available, main flows functional, test data prepared.
Exit: all High priority cases executed, no open Critical defects, Major defects documented with workarounds or fixes.

## 5. Test Deliverables
- Test_Plan (this document)
- Test_Cases.xlsx
- Bug_Reports.xlsx
- Test_Execution_Report.xlsx
- Postman_Collection.json (API checks, where the product has an API)

## 6. Environment
Web app in Chrome (desktop), Vouch web build, test accounts for both roles (freelancer and employer), sample job posts including known scam patterns.

## 7. Risks
- Date and boundary logic can hide defects that only appear on specific dates (month ends, leap years)
- Fixes can break related flows, so regression cases are re-run after every fix
