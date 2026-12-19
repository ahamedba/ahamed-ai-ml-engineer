# Week 1, Day 1: AI/ML basics and your working setup

Read `Week_01_Overview.md` first. Time: about 4 hours.

By the end of today you can explain the main AI and ML terms, run Python from a virtual environment, and show your first commits on GitHub.

Rules for today: write your notes in your own words. If you use AI, try first, then log it in `week-01/AI_INTERACTION_LOG.md`.

---

## Part 1: Concepts (notes only, no code)

Create `week-01/day-01/notes/ai-ml-fundamentals.md` (Step 6 shows the folder). Answer each checkpoint there.

### Step 1: AI, ML, Deep Learning, Generative AI
**Why it matters:** these words are used loosely. You will be asked to separate them.  
**Do:** read the four ideas, then write your own definitions.  
- **AI:** systems that do tasks we link with human intelligence (language, patterns, planning, decisions). It includes plain programmed rules.
- **Machine learning (ML):** a part of AI where a system learns patterns from data and uses them to predict or decide.
- **Deep learning:** a part of ML that uses neural networks with many layers.
- **Generative AI:** systems that create new text, images, audio or code. Most use deep learning.

**Expected:** a short note with four definitions and a small diagram of how they sit inside each other.  
**Checkpoint:** define the four terms in your own words. Which one is the widest?

### Step 2: Rules versus machine learning
**Why it matters:** ML is not always the right tool. Choosing well is part of the job.  
**Do:** read the table.

| | Rule-based program | Machine learning |
|---|---|---|
| You provide | Rules and input data | Example data and a target to learn |
| Behaviour comes from | Rules you wrote | A training process |
| Example | If order value is above a limit, flag it | Learn what past fraud looked like and score new orders |

If the rule is known, stable and easy to write, a rule is often better.
**Expected:** you can name one case for each side.  
**Checkpoint:** give one retail example that suits rules and one that suits ML. Say why.

### Step 3: ML vocabulary
**Why it matters:** the rest of the programme uses these words every day.  
**Do:** copy the table into your notes. Add a retail example to each row.

| Term | Meaning |
|---|---|
| Dataset | A collection of records |
| Record | One row or example |
| Feature | An input the model uses |
| Label / target | The outcome the model learns to predict |
| Model | What training produces |
| Training | Adjusting the model using data |
| Inference | Using a trained model on new input |
| Evaluation | Measuring performance on data not used for training |
| Overfitting | Fits the training data too closely and does badly on new data |

**Expected:** each row has your own example.  
**Checkpoint:** for a store predicting next week's sales, name one feature and the target. Why test on data the model has not seen?

### Step 4: The ML project lifecycle
**Why it matters:** it shows that training is one stage of many.  
**Do:** put these stages in order in your notes and write one line on each: define the business problem; collect and understand data; prepare data and features; set a baseline; train; evaluate; deploy; monitor.  
**Expected:** a numbered list of eight stages.  
**Checkpoint:** why does the first stage come before any data work? Can every business problem be solved with ML? Explain with an example.

---

## Part 2: Set up your workspace

### Step 5: Install and check the tools
**Why it matters:** every later day depends on a working setup.  
**Do:** install Python 3 (https://www.python.org/downloads/), Visual Studio Code (https://code.visualstudio.com/), the Microsoft Python extension in VS Code, and Git (https://git-scm.com/downloads). Make a GitHub account at https://github.com/ if you have none. Open a terminal in VS Code (Terminal, then New Terminal) and run:  
```
python --version
python -m pip --version
git --version
```
If `python` is not recognised, try `py --version`.
**Expected:** each command prints a version number. Python shows 3.x.  
**Evidence:** screenshot of the three versions, saved to Drive `02 - Ahamed Submissions\Week_01\Day-01\`.  
**Checkpoint:** what does each of the three commands tell you? If one fails, what do you write down before asking for help?

### Step 6: Get your repository and make the folders
**Why it matters:** your work lives in one repository with a clear layout.  
**Do:** use the repository the mentor gave you. Clone it, or open it if it is already on your computer. Do not create a second one. If you are unsure which one, ask before your first commit.  
```
git clone <your-repository-url>
```
Open the folder in VS Code. Create:
```
week-01/day-01/notes/ai-ml-fundamentals.md
week-01/day-01/python/
week-01/day-02/exercises/
week-01/learning-log.md
```
**Expected:** `git status` shows the new files as untracked.  
**Checkpoint:** what is the difference between Git and GitHub?

### Step 7: Virtual environment
**Why it matters:** it keeps each project's packages separate, so one project cannot break another.  
**Do:** in the repository root, run:  
```
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```
On macOS or Linux, activate with `source .venv/bin/activate`.
If PowerShell blocks the activation script, do not change system security settings. Use the VS Code interpreter selector (Ctrl+Shift+P, "Python: Select Interpreter", choose the `.venv` one) or ask the mentor.
Then create a file `.gitignore` in the repository root (or open it if it exists) and make sure it contains the lines `.venv/` and `__pycache__/`.
**Expected:** the prompt starts with `(.venv)`. `python -c "import sys; print(sys.prefix)"` prints a path ending in `.venv`.  
**Checkpoint:** why use a virtual environment? Why must `.venv/` stay out of Git?

### Step 8: Your first script
**Why it matters:** running a file from the terminal is the basis of everything else.  
**Do:** create `week-01/day-01/python/hello.py` with three `print()` lines of your own: your name, what you are learning, and your goal. Run it from the repository root:  
```
python week-01/day-01/python/hello.py
```
**Expected:** your three lines appear in the terminal.  
**Checkpoint:** explain each line of your file. What does `print` do? What happens if you run the command from another folder?

---

## Part 3: Commits and evidence

### Step 9: First commits
**Why it matters:** commits are a dated record of your work. A small commit is easy to review and undo.  
**Do:** tell Git who you are, using your own account details. Never put a password or token in a file.  
```
git config user.name "Your Name"
git config user.email "your-email-for-github"
git status
git add week-01/day-01/notes
git commit -m "docs: add Day 1 AI and ML notes"
git add week-01/day-01/python .gitignore
git commit -m "feat: add hello.py first script"
git log --oneline
git push
```
If Git asks you to sign in, use GitHub's own sign-in. Follow GitHub's official help.
**Expected:** `git log --oneline` shows your two new commits at the top. The files are visible on github.com after the push.  
**Checkpoint:** what does `git add` do, and what does `git commit` do? Why two commits and not one?

### Step 10: The evidence habit
**Why it matters:** from now on, every day ends with proof. Habit is easier than catch-up.  
**Do:**  
1. In `week-01/learning-log.md`, add one entry for today using these headings: Concept learned, Exercise attempted, Error met, Diagnosis, Fix.
2. If you used AI today, add an entry to `week-01/AI_INTERACTION_LOG.md` and export the chat to `Week_01\Day-01\` in Drive.
3. Commit the log files.
4. Check that no password, key or personal data is in anything you pushed.

**Expected:** the log has an entry, the commit is on GitHub, the Drive folder holds your screenshot.  
**Checkpoint:** what is the difference between the learning log and the AI log?

---

## Day 1 done when

- [ ] I can explain AI, ML, deep learning and generative AI, and the difference between rules and ML.
- [ ] `python --version`, `pip` and `git --version` work.
- [ ] My virtual environment is active and `.venv/` is ignored by Git.
- [ ] `hello.py` runs from the terminal.
- [ ] At least two commits are on GitHub.
- [ ] My learning log and (if used) AI log are updated.
