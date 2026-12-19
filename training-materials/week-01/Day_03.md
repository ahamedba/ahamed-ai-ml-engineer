# Week 1, Day 3: Retail sales project, problem and design

Time: about 4 hours. Today you understand the problem and plan the solution. Tomorrow (Day 4) you build and test it.

**AI rule for today:** steps marked **[AI OFF]** are the thinking steps. Do them with no AI, no copied text and no web solutions. The thinking is the point. After your own attempt, AI is allowed for the other steps, for explanation and hints only. Log any use in `retail-sales-intelligence/AI_INTERACTION_LOG.md`.

---

## Part 1: Set up the project

### Step 1: Create the project folder
**Why it matters:** a clear layout makes the project easy to run and to explain. This project grows over the programme.  
**Do:** inside `week-01/` create `retail-sales-intelligence/` with these folders: `data/`, `output/`, `src/`, `tests/`, `docs/`, `practice/`. Open that folder as the project root in VS Code. Create files only when a step asks for them, so none sit empty.  
**Expected:** the folders exist. `python --version` works in the VS Code terminal with `(.venv)` active.  
**Checkpoint:** why do we open the project folder as the root, and run commands from there?

### Step 2: Smoke test
**Why it matters:** it proves the setup works before you add anything.  
**Do:** create `src/main.py`:  
```python
print("Retail Sales Intelligence - Day 3")
print("Environment check successful.")
```
Run it from the project root: `python src/main.py`.
**Expected:**  
```
Retail Sales Intelligence - Day 3
Environment check successful.
```
**Checkpoint:** if the output does not appear, which three things do you check first?

---

## Part 2: Understand the problem [AI OFF]

### Step 3: The business scenario
**Why it matters:** code written before the problem is clear solves the wrong problem.  
**Do:** read this and nothing else yet.

> A small retail business records each sale in a CSV file. The store manager wants a weekly summary: how much the store sold, how many units, the average value of a transaction, revenue for each product, and whether the store reached a revenue target. Build a Python command-line application that reads the CSV, checks the data, calculates these figures and writes reports.

**Expected:** you understand every word.  
**Checkpoint:** write the problem in 3 to 5 sentences in your own words. Who is the user, and what do they get?

### Step 4: Requirements in your own words [AI OFF]
**Why it matters:** requirements are the agreement between you and the business. Tests come from them.  
**Do:** create `docs/design_notes.md`. Write a section called "Requirements" with a table of two columns: category and your analysis. Cover each of these categories: business problem, input, outputs, core calculations, validation, constraints, assumptions, invalid-row policy, target rule.

Fixed rules of this exercise (not your choice, use them as given):
- Dates use the format YYYY-MM-DD.
- A quantity of zero is accepted and adds no revenue. A negative quantity is rejected.
- An invalid row is rejected and recorded with its row number and a reason. The program carries on with the other rows.
- The target is achieved when total valid revenue is greater than or equal to the target.
- The source CSV is never changed. No tax, shipping, refund or currency rules.

**Expected:** every category is filled in, in your words, with no row left blank.  
**Checkpoint:** for each row of your table, explain in one sentence why a developer needs it.

### Step 5: Acceptance criteria [AI OFF]
**Why it matters:** these are checks anyone can run to decide if the project is done.  
**Do:** in `docs/design_notes.md`, add "Acceptance criteria". Write at least eight sentences that you can check by looking at the program or its output. Each one should be true or false. Think about: how the input is read; what happens to each row; whether the source file changes; how revenue per row is calculated; what the summary contains; what the product report contains; what the rejected-row report contains when nothing is rejected; where files are written; what the user sees when the input file does not exist; what you must be able to explain or change yourself.  
**Expected:** a numbered list. No sentence says "works well" or "is correct".  
**Checkpoint:** pick one criterion and describe a test that would prove it true or false.

### Step 6: Questions and assumptions [AI OFF]
**Why it matters:** with a real client, an unclear rule is a question, not a guess.  
**Do:** in `docs/design_notes.md`, add "Questions for a real client". Write three questions you would ask about rules this exercise does not settle. Do not invent the answers. For this exercise, the fixed rules in Step 4 apply.  
**Expected:** three questions, no answers.  
**Checkpoint:** why is "I assumed it" a weak reply to a client?

---

## Part 3: Design before code

### Step 7: Data structures [AI OFF]
**Why it matters:** the data shape decides how simple the code is.  
**Do:** a CSV reader gives every field as text. You convert the values before arithmetic. One transaction can be a dictionary:  
```python
transaction = {
    "transaction_id": "T001",
    "date": "2026-11-17",
    "product": "Notebook",
    "quantity": 10,
    "unit_price": 50.0,
    "revenue": 500.0
}
```
In `docs/design_notes.md`, add "Data structures". Write a list that holds two transactions of your own (use made-up products). Add two or three lines on what each structure is for. Also say what structure you would use to hold revenue per product.
**Expected:** a list of two dictionaries, plus your reasoning.  
**Checkpoint:** why a dictionary for one transaction and a list for many? Why a dictionary for product totals?

### Step 8: Pseudocode [AI OFF]
**Why it matters:** if you can write the steps in plain words, coding is translation.  
**Do:** in `docs/design_notes.md`, add "Solution approach". Write the program as plain-English steps between START and END. Include: reading the input path and target; loading rows; two empty lists (valid and rejected); a loop that checks each row and keeps its row number; what happens when a row is valid and when it is not; the totals, the average and the per-product revenue; the target comparison; the three reports; a completion message.  
**Expected:** 15 to 25 lines of your own words. No Python syntax.  
**Checkpoint:** what happens to an invalid row? Why does the program carry on rather than stop at the first bad row?

---

## Part 4: Practice the building blocks

Create these files in `practice/`. Try first. AI may explain after your attempt (log it).

### Step 9: Functions, loops, dictionaries, exceptions
**Why it matters:** these four patterns are the whole project in small form.  
**Do:**  
1. `practice_functions.py`: write `calculate_revenue(quantity, unit_price)` that returns the product. Print the result for (3, 25.0) and (0, 25.0).
2. `practice_loops.py`: loop over `[100.0, 250.0, 50.0]` to get the total and the average. Add a check so an empty list does not divide by zero.
3. `practice_dict.py`: build `product_revenue` with a Notebook transaction of 500, a second Notebook of 250 and a Pen of 200, using `if product in product_revenue`.
4. `practice_errors.py`: start with `raw_quantity = "ten"`. Use `try` and `except ValueError` around `int(raw_quantity)` and print a clear message. Then try `"10"` and `"-2"`.

**Expected:**  
- (3, 25.0) gives 75.0 and (0, 25.0) gives 0.0.
- Total 400.0, average 133.33 (about), and no crash on an empty list.
- Notebook 750 and Pen 200.
- `"ten"` prints your message. `"10"` converts. `"-2"` converts without error.

**Checkpoint:** why return a value instead of printing inside a function? Why does `"-2"` need a different check from `"ten"`? Why catch `ValueError` and not every exception?

---

## Part 5: The data and the loader

### Step 10: Create the training CSV
**Why it matters:** this file is the shared input. Everyone's numbers must come from the same data.  
**Do:** create `data/sales_transactions.csv` with exactly this content. No spaces around the commas.  
```
transaction_id,date,product,quantity,unit_price
T001,2026-11-17,Notebook,10,50
T002,2026-11-17,Pen,20,10
T003,2026-11-18,Notebook,5,50
T004,2026-11-18,Folder,8,25
T005,2026-11-18,Pen,12,10
```
**Expected:** one header line and five data rows.  
**Checkpoint:** which five column names does the file have?

### Step 11: Read the CSV
**Why it matters:** loading is the first stage of the data flow. You will be asked to explain it.  
**Do:** create `src/data_loader.py`:  
```python
import csv

def load_csv(file_path):
    rows = []

    with open(file_path, mode="r", newline="", encoding="utf-8") as file:
        reader = csv.DictReader(file)
        for row in reader:
            rows.append(row)

    return rows
```
Test it by adding this at the bottom, running `python src/data_loader.py` from the project root, then removing the block:
```python
if __name__ == "__main__":
    records = load_csv("data/sales_transactions.csv")
    print("Rows loaded:", len(records))
    print(records[0])
```
**Expected:** `Rows loaded: 5`, then the first row as a dictionary. Every value, even the quantity, is text (in quotes).  
**Checkpoint:** what does `csv.DictReader` do, and what type are the values it gives? What does the `with` block do?

### Step 12: Hand calculation [AI OFF]
**Why it matters:** you need your own expected numbers before the program gives any. Then you test the program, and the program does not test you.  
**Do:** from the CSV, work out by hand, and write in `docs/design_notes.md`: revenue of each row, total revenue, total units, average transaction value, revenue of each product, and the target status for a target of 1000.  
**Expected:** a short table of your own numbers.  
**Checkpoint:** how did you check your own arithmetic?

---

## Part 6: Evidence

### Step 13: Commit and log
**Why it matters:** small commits and a daily log give a reviewer a clear record of what you did and why.  
**Do:**  
1. Add a short `README.md` stub in the project root with the project name and one line on what it is. Tomorrow you write it fully.
2. Create `AI_INTERACTION_LOG.md` in the project root, with the headings given in Day 4 Step 12, only if you used AI.
3. Commit in small steps, for example `docs: add requirements and design notes`, `feat: add practice exercises`, `feat: add CSV loader`. Push.
4. Add the day's entry to `week-01/learning-log.md`. Export any AI chat to Drive `02 - Ahamed Submissions\Week_01\Day-03\`.

**Expected:** at least three commits, visible on GitHub. The CSV is unchanged.  
**Checkpoint:** which part of today's design would you change if the manager asked for revenue per day as well?

---

## Day 3 done when

- [ ] I wrote requirements, acceptance criteria, questions, data structures and pseudocode in my own words with no AI.
- [ ] My practice files run and match their expected results.
- [ ] `data/sales_transactions.csv` is exactly as given and `load_csv` loads 5 rows.
- [ ] I have my own hand-calculated numbers.
- [ ] My work is committed and pushed.
