# Day 3 Handbook Corrections

The Day 3 handbook (Version 2.0) has two errors. They are in the handbook, not in your work. Please read this before you start, and again before you test.

## Correction 1: the expected revenue and average are wrong

Step 19 (the results table) and test T01 in Step 23 say:

- Total revenue 1,250.00
- Average transaction value 250.00

The correct values for the five training rows (T001 to T005) are:

| Metric | Correct result |
|---|---|
| Valid transactions | 5 |
| Rejected transactions | 0 |
| Total units sold | 55 |
| Total revenue | **1,270.00** |
| Average transaction value | **254.00** |
| Notebook revenue | 750.00 |
| Pen revenue | 320.00 |
| Folder revenue | 200.00 |
| Target status for target 1,000 | TARGET ACHIEVED |

Check it by hand:

- Notebook: 10 x 50 + 5 x 50 = 750
- Pen: 20 x 10 + 12 x 10 = 320
- Folder: 8 x 25 = 200
- Total: 750 + 320 + 200 = 1,270
- Average: 1,270 / 5 = 254

Use these values in test T01. Do not change your program to produce 1,250.00. If your program prints 1,270.00 and 254.00, it is correct.

## Correction 2: the summary report writes literal `\n` text

In Step 18, the `write_summary` function uses `"\\n"` at the end of each line, for example:

```python
file.write("RETAIL SALES SUMMARY\\n")
```

In Python, `\\n` is a backslash followed by the letter n. It is not a line break, so the whole summary would appear on one line with `\n` written in the text.

Use a single backslash instead:

```python
file.write("RETAIL SALES SUMMARY\n")
```

Change it on all seven lines of `write_summary`. After you run the program, open `output/sales_summary.txt` and confirm that each item is on its own line.

## What to do

1. Apply both corrections before you run the program for evidence.
2. Record both in your README under "Known limitations" or in your learning log, with a sentence explaining what you found and how you checked it.
3. If you find another difference between the handbook and your results, do not hide it. Write it down and bring it to the mentor review.
