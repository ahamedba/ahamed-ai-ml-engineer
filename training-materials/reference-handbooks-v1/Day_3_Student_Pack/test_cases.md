# Test Cases - Day 3 Retail Sales Intelligence

A test is complete only when the actual result is compared with the expected result and any difference is investigated.

Fill in the "Actual result" and "Pass?" columns after you run each test. Write what you really observed. If a test fails, record the cause and the fix underneath the table.

| Test ID | Test | Expected result | Actual result | Pass? |
|---|---|---|---|---|
| T01 | Run supplied clean dataset | 5 valid, 0 rejected, 55 units, revenue 1270.00, average 254.00 | | |
| T02 | Invalid quantity text | Row rejected with a clear reason | | |
| T03 | Negative quantity | Row rejected | | |
| T04 | Negative unit price | Row rejected | | |
| T05 | Invalid date format | Row rejected | | |
| T06 | Blank product | Row rejected | | |
| T07 | Zero quantity | Accepted with zero revenue | | |
| T08 | Target exactly equals revenue | Target achieved | | |
| T09 | Target above revenue | Target not achieved | | |
| T10 | Missing input file | Clear error; no unhandled traceback | | |
| T11 | Empty CSV with headers only | Zero totals; average 0; reports created | | |

## Hand calculation

Write one result that you calculated by hand (not with the program) and compare it with the program's output.

- What I calculated:
- My hand result:
- Program result:
- Match?

## Failures, causes and fixes

| Test ID | What went wrong | Cause | Fix | Re-run result |
|---|---|---|---|---|
| | | | | |
