# Week 1, Day 4: Build and test the retail sales project

Time: about 4 hours. You build the project you designed on Day 3, in modules inside `src/`, and test it against T01 to T11. Work in `week-01/retail-sales-intelligence/`. Run every command from that folder (the project root).

**AI rule:** try each step first. AI may explain or help you debug after your attempt. Log every use in `AI_INTERACTION_LOG.md`. The code in Steps 2 to 5 is given, so type it, run it and be ready to explain every line. The parts marked **[YOUR CODE]** are yours to write.

**Two corrections to the old handbook:**
1. The old expected total revenue 1,250.00 and average 250.00 are wrong. The corrected values are **1,270.00** and **254.00**. Compare them with your own Day 3 hand calculation.
2. The old report code writes `\\n`. Use a single `\n`, as below.

## Part 1: Build the modules

### Step 1: Check your starting point
**Why it matters:** the build rests on yesterday's work.  
**Do:** confirm `data/sales_transactions.csv` has the five rows from Day 3 and `python src/data_loader.py` still works (or `load_csv` is intact).  
**Expected:** `src/data_loader.py` contains `load_csv`. The CSV has a header and five data rows.  
**Checkpoint:** which of your Day 3 notes tell you what to build next?

### Step 2: Validate and convert each row
**Why it matters:** external data cannot be trusted. Validation turns text into safe values, so later code needs no checks.  
**Do:** create `src/data_validator.py`:  
```python
from datetime import datetime

def validate_transaction(row):
    required_fields = [
        "transaction_id", "date", "product", "quantity", "unit_price"
    ]

    for field in required_fields:
        value = row.get(field, "")
        if value is None or value.strip() == "":
            raise ValueError(f"Missing required field: {field}")

    try:
        datetime.strptime(row["date"], "%Y-%m-%d")
    except ValueError as error:
        raise ValueError("Date must use YYYY-MM-DD format") from error

    try:
        quantity = int(row["quantity"])
    except ValueError as error:
        raise ValueError("Quantity must be a whole number") from error

    try:
        unit_price = float(row["unit_price"])
    except ValueError as error:
        raise ValueError("Unit price must be numeric") from error

    if quantity < 0:
        raise ValueError("Quantity cannot be negative")

    if unit_price < 0:
        raise ValueError("Unit price cannot be negative")

    return {
        "transaction_id": row["transaction_id"].strip(),
        "date": row["date"].strip(),
        "product": row["product"].strip(),
        "quantity": quantity,
        "unit_price": unit_price
    }
```
Test it in a temporary script with a row dictionary: quantity "4" and price "12.5"; then "four"; then "-4"; then date "18-11-2026"; then a blank product.
**Expected:** the first returns `quantity` 4 and `unit_price` 12.5 as numbers. The others raise `ValueError` with: "Quantity must be a whole number", "Quantity cannot be negative", "Date must use YYYY-MM-DD format", "Missing required field: product".  
**Checkpoint:** what is the difference between a conversion error and a business-rule error? Why does validation come before calculation?

### Step 3: Calculate the metrics
**Why it matters:** this is the business answer the manager asked for.  
**Do:** create `src/sales_calculator.py`:  
```python
def calculate_summary(transactions):
    total_revenue = 0.0
    total_units = 0
    for transaction in transactions:
        total_revenue += transaction["quantity"] * transaction["unit_price"]
        total_units += transaction["quantity"]

    transaction_count = len(transactions)
    if transaction_count == 0:
        average_transaction_value = 0.0
    else:
        average_transaction_value = total_revenue / transaction_count

    return {
        "transaction_count": transaction_count,
        "total_revenue": total_revenue,
        "total_units": total_units,
        "average_transaction_value": average_transaction_value
    }


def calculate_product_revenue(transactions):
    totals = {}
    for transaction in transactions:
        product = transaction["product"]
        revenue = transaction["quantity"] * transaction["unit_price"]

        if product not in totals:
            totals[product] = 0.0
        totals[product] += revenue

    return totals
```
Test both with two transaction dictionaries of your own and compare with a hand calculation.
**Expected:** your function results match your hand numbers.  
**Checkpoint:** why does the average check for zero transactions? What is a risk of `float` for money?

### Step 4: Write the reports
**Why it matters:** the reports are what the manager actually reads.  
**Do:** create `src/report_generator.py`:  
```python
import csv
from pathlib import Path

def write_summary(summary, target, output_path):
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    status = "TARGET ACHIEVED" if summary["total_revenue"] >= target else "TARGET NOT ACHIEVED"

    with open(output_path, "w", encoding="utf-8") as file:
        file.write("RETAIL SALES SUMMARY\n")
        file.write(f"Valid transactions: {summary['transaction_count']}\n")
        file.write(f"Total units sold: {summary['total_units']}\n")
        file.write(f"Total revenue: {summary['total_revenue']:.2f}\n")
        file.write(f"Average transaction value: {summary['average_transaction_value']:.2f}\n")
        file.write(f"Revenue target: {target:.2f}\n")
        file.write(f"Target status: {status}\n")


def write_product_report(product_totals, output_path):
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w", newline="", encoding="utf-8") as file:
        writer = csv.writer(file)
        writer.writerow(["product", "revenue"])
        for product, revenue in sorted(product_totals.items()):
            writer.writerow([product, f"{revenue:.2f}"])


def write_rejected_report(rejected_rows, output_path):
    Path(output_path).parent.mkdir(parents=True, exist_ok=True)
    with open(output_path, "w", newline="", encoding="utf-8") as file:
        writer = csv.writer(file)
        writer.writerow(["row_number", "reason"])
        for item in rejected_rows:
            writer.writerow([item["row_number"], item["reason"]])
```
**Expected:** after the next step, `output/` holds `sales_summary.txt`, `product_revenue.csv` and `rejected_rows.csv`. The rejected report has its header even when nothing is rejected.  
**Checkpoint:** why does the `>=` in the target check matter? What would change with `>`?

### Step 5: Connect it in `main.py`
**Why it matters:** `main.py` joins the modules. It is the data flow you will explain on Day 5.  
**Do:** replace the smoke test in `src/main.py`:  
```python
from data_loader import load_csv
from data_validator import validate_transaction
from sales_calculator import calculate_summary, calculate_product_revenue
from report_generator import (
    write_summary, write_product_report, write_rejected_report
)

def run_application():
    input_path = "data/sales_transactions.csv"
    revenue_target = 1000.0

    raw_rows = load_csv(input_path)
    valid_transactions = []
    rejected_rows = []

    # DictReader data rows start on CSV line 2 because line 1 is the header.
    for row_number, row in enumerate(raw_rows, start=2):
        try:
            transaction = validate_transaction(row)
            valid_transactions.append(transaction)
        except ValueError as error:
            rejected_rows.append({
                "row_number": row_number,
                "reason": str(error)
            })

    summary = calculate_summary(valid_transactions)
    product_totals = calculate_product_revenue(valid_transactions)

    write_summary(summary, revenue_target, "output/sales_summary.txt")
    write_product_report(product_totals, "output/product_revenue.csv")
    write_rejected_report(rejected_rows, "output/rejected_rows.csv")

    print("Processing completed.")
    print("Valid rows:", len(valid_transactions))
    print("Rejected rows:", len(rejected_rows))
    print("Total revenue:", f"{summary['total_revenue']:.2f}")
    print("Reports saved in the output folder.")

if __name__ == "__main__":
    run_application()
```
Run `python src/main.py`.
**Expected console output:**  
```
Processing completed.
Valid rows: 5
Rejected rows: 0
Total revenue: 1270.00
Reports saved in the output folder.
```
**Expected files (corrected values):**  
- `output/sales_summary.txt` has seven separate lines: valid transactions 5, total units sold 55, total revenue 1270.00, average transaction value 254.00, revenue target 1000.00, target status TARGET ACHIEVED. If you see one long line with `\n` in it, you typed `\\n`. Fix it.
- `output/product_revenue.csv`: Folder 200.00, Notebook 750.00, Pen 320.00, sorted by product name.
- `output/rejected_rows.csv`: the header `row_number,reason` only.

Compare with your Day 3 hand numbers. If they differ, do not edit the expected values. Trace the calculation.
**Checkpoint:** follow one CSV row from the file to the reports. Why `start=2` in `enumerate`?

## Part 2: Make it better [YOUR CODE]

### Step 6: A `--target` option [YOUR CODE]
**Why it matters:** a fixed target in the code is not useful to a manager.  
**Do:** add a command-line option `--target` with a default of 1000.0. Reject a negative target with a clear message. Read the official `argparse` documentation (https://docs.python.org/3/library/argparse.html). Write it yourself.  
**Expected:** with no option, the target is 1000.00. With `--target 1270`, the status is TARGET ACHIEVED. A negative target is refused with a clear message.  
**Checkpoint:** explain what `argparse` does for you and what your code does with the value.

### Step 7: Missing input file [YOUR CODE]
**Why it matters:** users make mistakes. A clean message beats a traceback.  
**Do:** temporarily rename the CSV and run the program. Read the error. Then add a handler for `FileNotFoundError` only. Print a message such as "Input file not found: ..." and exit cleanly. Rename the CSV back.  
**Expected:** before your fix, a traceback ending in `FileNotFoundError`. After it, one clear line and no traceback.  
**Checkpoint:** why catch only `FileNotFoundError`, not every exception?

## Part 3: Test

### Step 8: Test data [YOUR CODE]
**Why it matters:** tests with bad data show that validation works. Never damage the training file.  
**Do:** create `data/sales_transactions_test.csv`. Write the rows yourself, one per case: a valid row, quantity given as text, negative quantity, negative unit price, a date in the wrong format (day first), a blank product, and zero quantity.

Before running, work out by hand which rows are accepted, which are rejected, and the expected revenue. Run the program on it. Either temporarily change `input_path`, or add an input option of your own. Put it back afterwards. Each run overwrites `output/`, so copy or screenshot results first.
**Expected:** each bad row appears in `rejected_rows.csv` with its row number and a reason. The valid row and the zero-quantity row are accepted.  
**Checkpoint:** what are the row numbers of your rejected rows, and why are they not counted from 0?

### Step 9: The test table
**Why it matters:** a test is finished when the actual result is compared with the expected result.  
**Do:** create `tests/test_cases.md` with this table. Fill in the last column with what you really observed.

| ID | Test | Expected result | Actual result / Pass? |
|---|---|---|---|
| T01 | Supplied clean dataset | 5 valid, 0 rejected, revenue 1270.00 (corrected value) | |
| T02 | Quantity as text | Row rejected with a clear reason | |
| T03 | Negative quantity | Row rejected | |
| T04 | Negative unit price | Row rejected | |
| T05 | Date in wrong format | Row rejected | |
| T06 | Blank product | Row rejected | |
| T07 | Zero quantity | Accepted with zero revenue | |
| T08 | Target exactly equals revenue (1270) | TARGET ACHIEVED | |
| T09 | Target above revenue (more than 1270) | TARGET NOT ACHIEVED | |
| T10 | Missing input file | Clear message, no unhandled traceback | |
| T11 | CSV with the header only | 0 valid, 0 rejected, revenue 0.00, average 0.00, all three reports created, rejected report has only the header | |

For T11, the default target of 1000 gives TARGET NOT ACHIEVED. T08 and T09 need your `--target` option (Step 6). T10 needs your fix (Step 7).
**Expected:** every row has a result you saw.  
**Checkpoint:** if a test fails, what do you do first? Why must you not change the expected value?

### Step 10: Run and debug
**Why it matters:** finding the cause beats guessing.  
**Do:** run all eleven tests. When one fails: reproduce it with the same input; read the full error and note file and line; check the raw value, then the converted value; check the calculation by hand; make one change; rerun the failing test and then the earlier ones; write the cause and fix in your learning log.  
**Expected:** all eleven match. Failures that you fixed are in your log.  
**Checkpoint:** describe one failure (or one you caused on purpose), its cause and its fix.

## Part 4: Document and hand in

### Step 11: README [YOUR CODE]
**Why it matters:** another developer must be able to run your project without asking you.  
**Do:** write `README.md` in your own words, with these headings: 1 Problem statement; 2 Requirements and acceptance criteria; 3 Assumptions and exclusions; 4 Project structure; 5 Environment and Python version; 6 Setup instructions; 7 How to run (two example commands: default target and `--target`); 8 Input CSV format; 9 Output files; 10 Validation and rejected-row policy; 11 Test cases and results; 12 Known limitations; 13 Future improvements. Reuse your Day 3 notes.  
**Expected:** a stranger could run `python src/main.py` from your README alone.  
**Checkpoint:** which limitation of your project matters most, and what would you do about it?

### Step 12: AI Interaction Log [YOUR CODE]
**Why it matters:** it shows that you used AI as a helper and still own the work.  
**Do:** in `AI_INTERACTION_LOG.md`, add one entry per meaningful use, with these headings: Task or question; My understanding before using AI; My independent attempt; Prompt sent to AI; AI response or short faithful summary; What I accepted; What I rejected or changed, and why; How I tested the suggestion; What I can now explain without AI; Remaining questions. Do not write an independent attempt after seeing the answer. If you did not use AI, say so in one line.  
**Expected:** each entry has every heading and is honest.  
**Checkpoint:** which AI suggestion did you not accept, and why?

### Step 13: Commit and push
**Why it matters:** your history shows how the work grew.  
**Do:** commit in small steps (for example `feat: add validator`, `feat: add reports`, `feat: add --target option`, `fix: handle missing input file`, `docs: add README and test table`). Run `git status`. Push. Check on github.com. No secrets or personal data anywhere.  
**Expected:** a commit history with clear messages and the original training CSV unchanged.  
**Checkpoint:** what does `git status` tell you before a commit?

### Step 14: Fresh-clone run and evidence
**Why it matters:** "works on my machine" does not count. Day 5 starts from a fresh clone.  
**Do:** clone your repository into a new empty folder, open the project folder and run `python src/main.py` there. Record your screen while you do this and while you explain the data flow of your code (a few minutes). Save the recording, a screenshot of the test table and your AI chat export in Drive `02 - Ahamed Submissions\Week_01\Day-04\`.  
**Expected:** the fresh clone produces the same output as Step 5.  
**Checkpoint:** prepare for Day 5. Without AI, practise: explaining the path of one CSV row, predicting the output after you change one row of the CSV, and adding one new validation rule.

## Day 4 done when

- [ ] `python src/main.py` runs from the project root and gives the corrected values (1270.00 and 254.00).
- [ ] `sales_summary.txt` has separate lines, and all three reports are created.
- [ ] `--target` and missing-file handling are written by me.
- [ ] T01 to T11 have expected and actual results.
- [ ] README and AI log are complete, and my work is pushed.
- [ ] The fresh-clone run works and the recording is in Drive.
