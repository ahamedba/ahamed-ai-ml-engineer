# Week 1, Day 2: Python foundations

Time: about 4 hours. Work in `week-01/day-02/exercises/`. One small `.py` file per step. Run each file from the repository root with the virtual environment active, for example `python week-01/day-02/exercises/types_demo.py`.

Rule for today: type the examples yourself. Run them, change them, break them on purpose. Log AI use in `week-01/AI_INTERACTION_LOG.md`, after your own attempt.

---

## Part 1: Building blocks

### Step 1: Warm-up
**Why it matters:** you confirm yesterday's setup still works.  
**Do:** open the repository in VS Code, activate `.venv`, run `hello.py`.  
**Expected:** your three lines print, and the prompt shows `(.venv)`.  
**Checkpoint:** what would you check first if `python` was not found?

### Step 2: Variables and types
**Why it matters:** every value has a type, and the type decides what you can do with it.  
**Do:** create `types_demo.py`:  
```python
customer_name = "Ravi"
quantity = 3
unit_price = 125.50
is_member = True

print(customer_name)
print(type(quantity))
print(type(unit_price))
print(type(is_member))
```
Then add your own variable of type `None` and print its type.
**Expected:** `Ravi`, `<class 'int'>`, `<class 'float'>`, `<class 'bool'>`.  
**Checkpoint:** what is a variable? What type is `12`, `12.5`, `'12'` and `True`?

### Step 3: Input and conversion
**Why it matters:** `input()` always gives text. Arithmetic needs numbers.  
**Do:** create `order_input.py`:  
```python
name = input("Enter your name: ")
quantity = int(input("Enter quantity: "))
price = float(input("Enter unit price: "))
total = quantity * price
print(f"{name}, order total = {total:.2f}")
```
Run it with Ravi, 3 and 125.50. Run it again and type `abc` for the quantity.
**Expected:** `Ravi, order total = 376.50`. The second run ends with a `ValueError` traceback.  
**Checkpoint:** what does `input()` return? Why is `int()` needed? Read the traceback and say which line failed.

### Step 4: Operators
**Why it matters:** these are the tools for every calculation and test.  
**Do:** create `operators.py`. Print these and compare with what you predicted before running: `17 / 5`, `17 // 5`, `17 % 5`, `2 ** 3`, `5 == 5`, `5 != 5`, `3 > 2 and 2 > 3`, `not False`. Use `+=` on a variable once.  
**Expected:** 3.4, 3, 2, 8, True, False, False, True.  
**Checkpoint:** what is the difference between `=` and `==`?

### Step 5: Conditions
**Why it matters:** programs decide. This is how a target is checked.  
**Do:** create `target_check.py`:  
```python
sales = 125000
if sales >= 100000:
    print("Target achieved")
elif sales >= 75000:
    print("Close to target")
else:
    print("Target not achieved")
```
Change `sales` to 80000, 50000 and exactly 100000.
**Expected:** "Target achieved", "Close to target", "Target not achieved", then "Target achieved" at exactly 100000.  
**Checkpoint:** why does 100000 count as achieved? What does indentation do in Python?

### Step 6: Loops
**Why it matters:** loops process many records with the same code.  
**Do:** create `loops_demo.py`:  
```python
daily_sales = [1200, 1500, 900, 1800]
for sale in daily_sales:
    print(sale)

index = 0
while index < len(daily_sales):
    print(daily_sales[index])
    index += 1
```
Then use `range()`, `break` and `continue` once each. If a loop never ends, press Ctrl+C.
**Expected:** the four values print twice.  
**Checkpoint:** when do you use `for` and when `while`? How do you stop an endless loop in the terminal, and what caused it?

### Step 7: Collections
**Why it matters:** real data comes as groups. The collection type decides how you use it.  
**Do:** create `collections_demo.py`:  
```python
sales = [1200, 1500, 900]
sales.append(1800)
print(sales[0])

coordinates = (13.08, 80.27)
print(coordinates[0])

customer = {"name": "Ravi", "city": "Chennai"}
print(customer["name"])

cities = {"Chennai", "Bengaluru", "Chennai"}
print(cities)
```
Then try to change `coordinates[0]` and read the error.
**Expected:** `1200`, `13.08`, `Ravi`, and a set with two cities (order may vary). The tuple change raises a `TypeError`.  
**Checkpoint:** when would you pick a list and when a dictionary? Why does the set show two cities?

### Step 8: Functions
**Why it matters:** functions split a problem into small, testable parts. Day 3 and Day 4 depend on them.  
**Do:** create `functions_demo.py`:  
```python
def calculate_total(quantity, unit_price):
    return quantity * unit_price

order_total = calculate_total(4, 125.50)
print(f"Order total: {order_total:.2f}")
```
Call it again with a quantity of 0.
**Expected:** `Order total: 502.00`, then `0.00` for quantity 0.  
**Checkpoint:** what are parameters, arguments and a return value? What is the difference between `print()` and `return`?

---

## Part 2: Errors and debugging

### Step 9: Break things on purpose
**Why it matters:** errors are normal. Reading them calmly is a core skill.  
**Do:** create `errors_lab.py`. Cause each of these errors one at a time and read the traceback: `SyntaxError`, `NameError`, `TypeError`, `ValueError`, `ZeroDivisionError`, `IndexError`, `KeyError`. Then use this method on each: read the whole traceback, find the file and line, check values and types, make the smallest example that fails, change one thing, rerun, write down the cause and the fix.  
**Expected:** you see each error name once, and fix each.  
**Checkpoint:** pick one traceback. Explain in your own words what it says and what you changed.

---

## Part 3: Exercises (write your own code)

For each exercise, make one file. Work out the expected result by hand first. Self-check values are given. If your answer differs, trace it. Do not change the self-check.

### Step 10: Exercises A to F
**Why it matters:** you practise on small tasks before the Day 3 project uses the same pieces.

- **A. Introduction** (`ex_a_intro.py`): ask for your name, city and learning goal. Print a formatted introduction.
- **B. Retail bill** (`ex_b_bill.py`): ask for product, quantity, unit price and a discount percentage. Show subtotal, discount and final amount. Reject a negative quantity or price. Handle text typed where a number is expected. Self-check: quantity 4, price 125.50, discount 10 gives subtotal 502.00, discount 50.20, final 451.80.
- **C. Target decision** (`ex_c_target.py`): ask for monthly sales and a target. Say whether the target was achieved, and show the shortfall or the amount above. Self-check: sales 90000, target 100000 gives a shortfall of 10000.
- **D. Weekly analysis** (`ex_d_weekly.py`): given a list of seven daily sales, use a loop to find total, average, highest and lowest. Self-check list: `[1200, 1500, 900, 1800, 1100, 1300, 1000]` gives total 8800, average 1257.14, highest 1800, lowest 900.
- **E. Customer record** (`ex_e_customer.py`): hold `customer_id`, `name`, `city` and `total_purchase` in a dictionary. Print selected fields.
- **F. Functions** (`ex_f_functions.py`): write separate functions for total sales, average sales and target achievement. Call each from a `main` section. Self-check, with the list from D and a target of 8000: total 8800, average 1257.14, target achieved.

**Expected:** all six files run and match the self-checks.  
**Checkpoint:** explain exercise B line by line, as if to a new learner. Why is a dictionary a good fit for exercise E?

---

## Part 4: Evidence

### Step 11: Commit and log
**Why it matters:** this is the habit that the Day 5 hand-off relies on.  
**Do:**  
1. Commit each exercise (or small group) with a clear message, for example `feat: add retail bill exercise`.
2. Add at least three problems you met today to `week-01/learning-log.md`, each with cause and fix.
3. If you used AI, log it and export the chat to Drive `02 - Ahamed Submissions\Week_01\Day-02\`.
4. `git push`, then check the files on github.com.
5. Add a short `week-01/day-02/README.md`: what is in the folder and how to run each file.

**Expected:** several commits for the day, a pushed repository, a log with three or more problems.  
**Checkpoint:** choose one problem from your log. What did you check first, and what finally showed the cause?

---

## Day 2 done when

- [ ] I can use variables, types, input, operators, conditions, loops, lists, dictionaries and functions.
- [ ] I can read a traceback and fix a basic error.
- [ ] Exercises A to F run and match their self-checks.
- [ ] My work is committed and pushed, and my logs are updated.
