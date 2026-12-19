# Day 3: Retail Sales Intelligence in Visual Studio Code

**For:** Ahamed Basha J (Basha)
**Status:** DRAFT for the mentor's review. Do not send to Basha until the mentor has approved it and filled in the boxes in section 0.2.
**Based on:** Day 3 Full Step-by-Step Training Handbook, Version 2.0 (called "the handbook" below), and the Day 1 and 2 handbook, sections 4.6 to 4.9 and 7.

---

## 0. Read this first

### 0.1 What you are doing and why

You will build the Day 3 Retail Sales Intelligence program as a normal Python project in Visual Studio Code (VS Code). You will not use browser notebooks for this work. Your existing notebooks stay as they are. Do not delete them.

The programme rule is: AI helps you, but you own the work. You must be able to explain, change and defend your own program without AI. Only your mentor decides whether you move forward.

Along the way you will collect evidence. The evidence is part of the steps below, so you collect it as you go. Do not try to create it at the end.

**What the evidence does and does not show.** Your commits, files, AI log and recordings show how you worked. They do not prove who wrote the code, and nobody claims that they do. The **live session with your mentor, where you work without AI, is what proves your learning.** The whole guide is designed to get you ready for that session.

### 0.2 Boxes your mentor fills in before sending (mentor: complete these)

| Item | Mentor's choice |
|---|---|
| Where the project folder lives (Step 4): Option A (inside your existing repo `ahamed-ai-ml-engineer`) or Option B (a new, separate repo) | `[MENTOR TO CHOOSE: A or B]` |
| If Option B: name of the new GitHub repository | `[MENTOR TO PROVIDE, if B]` |
| What happens to your existing notebooks | `[MENTOR TO CONFIRM]` (this guide starts the project fresh and leaves the notebooks untouched) |
| Your AI tool inside VS Code and how to export its chat history (Step 27) | `[TO BE CONFIRMED]` |
| Your operating system | Windows is assumed. `[MENTOR TO CONFIRM]` |
| Where to upload recordings and large files (Step 26) | `[MENTOR TO PROVIDE: shared Drive folder or other]` |

### 0.3 Two mistakes in the handbook. Do not "fix" your program to match them.

The handbook's code was run and checked. The program is right. Two places in the handbook text are wrong.

1. **Wrong expected totals.** In handbook Step 19 (the table of expected results) and in test T01 (Step 23), the handbook says total revenue is **1,250.00** and the average transaction value is **250.00**. The correct values for the 5-row training CSV are **total revenue 1,270.00** and **average transaction value 254.00**. The other handbook values (5 valid, 0 rejected, 55 units, Notebook 750.00, Pen 320.00, Folder 200.00, target 1,000 achieved) are correct. Use the corrected values everywhere, including test T01.
2. **Wrong line-break code in Step 18.** The handbook shows each line of `write_summary` ending with `\\n` (two backslashes and an n). In Python, that writes a backslash and the letter n into the file, not a line break. The whole summary then appears on one line. Use a single `\n`. The code in Step 16 of this guide already has it right. When you read the handbook, remember this difference.

If you ever find a number or instruction in the handbook that your program disagrees with, do not change the program to match. Work out the correct value yourself, by hand, then tell the mentor.

### 0.4 AI rule in one paragraph

Read Part 6 (the AI rules) before you start Step 7. In short: try it yourself first, write your attempt in `AI_INTERACTION_LOG.md` before you ask AI anything, ask for hints and explanations (not finished solutions), and keep AI off in the steps marked **[AI OFF]**.

### 0.5 How each step is written

Every step has a short **Why this matters** (what the tool or idea is, and what goes wrong without it), then **Do**, **Expected result**, and **Checkpoint**. After each checkpoint there is a **Checkpoint question**. You answer it in your own words in `evidence/checkpoint_answers.md`. This guide does not give the answers. Do not continue past a checkpoint until it is true and you can answer its question. If you are stuck, write down the exact error text and stop. Tell the mentor. Do not silently skip a step.

The handbook plans about 4 hours for this day's work. If a step takes longer, record the blocker in your notes and talk to the mentor before moving on.

### 0.6 Evidence list (what you will submit)

| ID | Evidence | Collected in | How you submit it |
|---|---|---|---|
| E1 | Small, dated commits. A commit before and after every AI-assisted change, with `AI-assisted` in the message of the "after" commit | Steps 4 to 25 | Push to GitHub. Show `git log` output (Step 25) |
| E2 | Terminal output or a short screen recording of the program running, including a fresh `git clone` into a new folder, then running the documented command | Steps 6, 17, 21, 25 | Text file or screenshot in `evidence/`. Recording uploaded to the place your mentor names |
| E3 | `tests/test_cases.md` with expected and actual results for T01 to T11 and at least one value you calculated by hand | Steps 15, 17, 21 | Committed file |
| E4 | `README.md`, including your requirements and pseudocode in your own words | Steps 7 to 10, 23 | Committed file |
| E5 | `AI_INTERACTION_LOG.md` in the handbook's format, with your own attempt recorded before any AI use | Throughout, Step 24 | Committed file |
| E6 | Exported AI chat or agent history for the day | Step 27 | File, screenshots or share link. **Method TO BE CONFIRMED** |
| E7 | A recorded walkthrough of 5 to 10 minutes following one CSV row through your code | Step 26 | Recording uploaded to the place your mentor names |
| E8 | The "ready for the live no-AI session" self-check | Step 28 | Committed file `evidence/self_check.md` |
| E9 | Your answers to the checkpoint questions, in your own words | Steps 1 to 28 | Committed file `evidence/checkpoint_answers.md` |

Small evidence files (text, screenshots) go in a folder called `evidence/` in your project. Recordings are large, so they are uploaded where the mentor tells you and linked from `evidence/evidence_index.md`.

### 0.7 A quick tour of VS Code (you will meet each of these again in the steps)

| Part of VS Code | Where it is | What it is for |
|---|---|---|
| Explorer | Top icon on the left, `Ctrl+Shift+E` | Shows the files and folders in the folder you opened. Create, rename and open files here (Step 3) |
| Integrated terminal | Bottom panel, `Ctrl+` then the backtick key, or **Terminal > New Terminal** | A command line inside VS Code. Commands run in the folder shown in its prompt (Step 1) |
| Command Palette | `Ctrl+Shift+P` | Search box for every VS Code command, for example `Python: Select Interpreter` (Step 5) |
| Status bar and interpreter | Blue strip at the bottom | Shows the Python version and the selected interpreter (Step 5) |
| Virtual environment (`.venv`) | A folder in your project | A private copy of Python for this project (Step 5) |
| Run Python File button | Triangle at the top right of an open `.py` file | Types the run command into the terminal for you (Step 6) |
| Problems panel | `Ctrl+Shift+M` | Lists errors VS Code finds before you run (Step 6) |
| Source Control panel | `Ctrl+Shift+G` | Shows changed files and the exact lines that changed (Steps 4, 22, 6.3) |

---

## Part 1. Install and verify your tools

### Step 1. Check Python, Git, VS Code and GitHub

**Why this matters.** Python is the program that runs your code. VS Code is the editor where you write the code and run it. The Microsoft Python extension teaches VS Code about Python: it underlines mistakes, offers the Run button and lets you choose which Python to use. Git saves the history of your work, and GitHub keeps a copy online. Without these, later errors look like bugs in your code when the real cause is a missing tool.

**VS Code concept: the integrated terminal.** The terminal is a command line inside VS Code (**Terminal > New Terminal**). You type a command and press Enter. Every command runs in the folder shown in the prompt. Many of your later errors come from running a command in the wrong folder.

**Do (Windows, primary).**

1. Install what is missing. Official download pages: Python 3 from python.org/downloads, VS Code from code.visualstudio.com, Git from git-scm.com/downloads. Create a free account at github.com if you do not have one. If these were installed on Day 1 or 2, verify them and do not reinstall.
2. When you run the Python installer, tick **Add python.exe to PATH** on the first screen.
3. Open VS Code. Open the Extensions view (`Ctrl+Shift+X`). Search for `Python`. Choose the one published by **Microsoft**. Click **Install**.
4. Open a terminal in VS Code: menu **Terminal > New Terminal**. Run these three commands, one at a time:

```
python --version
python -m pip --version
git --version
```

**Expected result.** Each command prints a version number. For example `Python 3.11.13` or newer 3.x, a `pip` version line that mentions your Python folder, and `git version 2.x.x`. Your numbers may be different. If `python` is not recognised, try `py --version`. If typing `python` opens the Microsoft Store, tell your mentor.

**macOS and Linux notes.** The command is usually `python3` (use `python3 --version`, `python3 -m pip --version`). Wherever this guide says `python` before the virtual environment exists, use `python3`. Install Git with your package manager or git-scm.com. The terminal is already a Unix shell, so ignore the PowerShell notes.

**Checkpoint.** Do not continue until all three commands print a version, the Microsoft Python extension shows as installed, and you can log in to github.com.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> In your own words: which of the tools in this step writes your code, which one runs it and which one saves its history?

### Step 2. Know the PowerShell execution-policy problem before it happens

**Why this matters.** Windows can block scripts that PowerShell tries to run. Activating a virtual environment is one such script. If you do not know this in advance, you may think you broke Python, or you may paste an unsafe command from the internet that switches a security setting off for the whole computer.

In Step 5 you will create a virtual environment ("venv": a private copy of Python for this project). On Windows PowerShell, activating a venv can fail with a red message like `running scripts is disabled on this system`. This is a Windows security setting.

**Rule from the handbook: do not change system security settings blindly.** Do not search for a command to switch the policy off and paste it in. Use one of these instead:

1. **Use the VS Code interpreter selector (Step 5).** This is the preferred way. VS Code then runs the right Python for you.
2. **Run Python from the venv by its path**, without activating anything. On Windows: `.venv\Scripts\python.exe src/main.py`. On macOS/Linux: `.venv/bin/python src/main.py`.
3. **Open a Command Prompt terminal in VS Code** instead of PowerShell: in the terminal panel, click the small arrow next to the `+` button and choose **Command Prompt**. There you can activate with `.venv\Scripts\activate.bat`.
4. **Ask the mentor** for guidance for your machine.

**Expected result.** You know that a policy error is not your mistake and which four options you have.

**Checkpoint.** Nothing to run yet. Do not continue until you can say which option you would try first.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Why should you not switch the policy off yourself, and which of the four options would you try first? Say why.

---

## Part 2. Create the project, the environment and the first run

### Step 3. Create the project folder and open it in VS Code

**Why this matters.** A project is one folder that holds everything for the program. The folder you open in VS Code is the **project root**. Without a clear root, the program cannot find `data/` and `output/`, and your files end up scattered.

**VS Code concept: the Explorer.** The Explorer (`Ctrl+Shift+E`, the top icon on the left) shows the files and folders inside the folder you opened. You create, rename and open files there. It shows the real file names, so you can see a mistake such as `main.py.txt`. It shows nothing outside the folder you opened. That is why you open the project folder itself, not its parent.

**Do.**

1. Decide where the folder goes. This depends on the mentor's choice in 0.2 (see Step 4 before you create it).
   - **Option A:** the folder `day-03-retail-sales-intelligence` goes **inside** your existing repo folder (the clone of `ahamed-ai-ml-engineer`).
   - **Option B:** the folder goes **outside** your existing repo folder, in a new place of your own, for example next to it. Never put a Git repository inside another one.
2. In VS Code, choose **File > Open Folder**, create the folder named exactly `day-03-retail-sales-intelligence`, and open it. **Open this folder itself, not its parent.** Your terminal starts in the folder VS Code has open. That is why this matters (see Step 6).
3. If VS Code asks "Do you trust the authors of the files in this folder?", choose **Yes, I trust the authors** for your own folder.
4. In the Explorer panel (left side, `Ctrl+Shift+E`), use the **New Folder** icon to create four folders: `data`, `output`, `src`, `tests`. Or run in the terminal (PowerShell): `mkdir data, output, src, tests`. (macOS/Linux: `mkdir data output src tests`.)
5. Do not create the other files yet. The handbook says: do not create every file and leave it empty. You create each file when a step asks.

**Expected result.** The Explorer shows `day-03-retail-sales-intelligence` with four empty folders. The terminal prompt ends with `day-03-retail-sales-intelligence`.

**Final layout you are working toward** (from the handbook, plus `.gitignore` and `evidence/` which this guide adds):

```
day-03-retail-sales-intelligence/
    .gitignore
    data/
        sales_transactions.csv
        sales_transactions_test.csv
    output/
    src/
        main.py
        data_loader.py
        data_validator.py
        sales_calculator.py
        report_generator.py
    tests/
        test_cases.md
    evidence/
        checkpoint_answers.md
    README.md
    AI_INTERACTION_LOG.md
```

**Checkpoint.** To check where your terminal is, run `Get-Location` (PowerShell) or `pwd` (macOS/Linux). The path must end in `day-03-retail-sales-intelligence`. Do not continue until it does.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> What is the project root? How can you check from the terminal that you are standing in it?

### Step 4. Git from the first minute

**Why this matters.** Git is a history book for your folder. Each commit is a dated page with a message. Without it, one wrong edit can destroy working code and you have no way back. With it, you can see what changed, when and why. Your mentor also uses the history to see how you worked. GitHub is a copy of that history on the internet, so it survives if your laptop fails.

**VS Code concept: the Source Control panel.** Open it with `Ctrl+Shift+G` (the branch icon on the left; a number shows how many files changed). It lists changed files. Click a file to see the old and new version side by side, with removed lines in red and added lines in green. This is how you review exactly what changed, including what an AI tool changed. The panel also has a message box and a commit button. In this guide you commit in the terminal, so you learn the commands, and you use the panel to look at changes.

Git records every saved state of your work with a date and a message. Your commits are the main evidence of how you worked (E1).

**Do. Follow Option A or Option B, as your mentor chose in 0.2.**

**First, in both options, set your identity once.** Use the name and email of your own GitHub account:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Expected result.** Both commands print nothing. To check, run `git config --global user.name` and `git config --global user.email`. Each prints back what you set.

Never put passwords or tokens in any file.

**Option A: project inside your existing repo.** Do not run `git init`. The repo already exists.

1. In the terminal, in your project folder (Git finds the repo in the parent folder), run:

```
git status
git remote -v
git branch --show-current
git pull
```

**Expected result (Option A).** `git remote -v` shows `ahamed-ai-ml-engineer` in the URL. The branch is `main`. `git pull` says `Already up to date.` or updates the files. VS Code may ask whether to open the parent repository for source control. Say yes. The Git commands in the terminal work either way.

**Option B: a new, separate repo.**

1. On github.com click **New repository**. Use the name your mentor gave. Leave "Add a README" **unticked**. Copy the repository URL.
2. In the terminal, inside `day-03-retail-sales-intelligence`, run:

```
git init
git branch -M main
git remote add origin <the repository URL you copied>
git remote -v
```

**Expected result (Option B).** `git init` prints `Initialized empty Git repository`. `git branch -M main` prints nothing. `git remote add origin ...` prints nothing. `git remote -v` shows your URL twice (fetch and push).

**Both options. Make your first commit.**

1. Create a file `.gitignore` in the project folder (Explorer > New File). Put these two lines in it, so that your virtual environment and Python cache files are never committed:

```
.venv/
__pycache__/
```

2. Run:

```
git status
git add .
git status
git commit -m "chore: add .gitignore for Day 3 project"
git push -u origin main
```

Git may show a warning that says `LF will be replaced by CRLF`. It is harmless on Windows. The first push may open a browser window to sign in to GitHub. Do that. If it asks for a password in the terminal, stop and ask the mentor. Do not paste a token into any file.

**Expected result.** The first `git status` lists `.gitignore` as untracked. The second shows it as "to be committed". The commit prints `1 file changed`. The push finishes without an error. On github.com, the file `.gitignore` is visible (Option A: inside the folder `day-03-retail-sales-intelligence`).

**How to commit from now on.** Commit small and often, after each step that says **Commit**. The message says what you did, for example `feat: add CSV loader` or `docs: add requirements table`. Before each commit run `git status` to see what you are committing.

**The commit routine, and what you should see.** Every line that says **Commit** in this guide means these four commands, with the message given in that step:

```
git add .
git status
git commit -m "<message>"
git push
```

**Expected result of the routine.** `git add .` prints nothing (it may print the `LF will be replaced by CRLF` warning, which is harmless). `git status` lists your files under "Changes to be committed". `git commit` prints a line such as `3 files changed, 40 insertions(+)` (the numbers differ). `git push` ends with a line containing `main -> main` and no error. Run `git status` once more: it says `nothing to commit, working tree clean`. If `git commit` says `nothing to commit`, you forgot to save the file or you are in the wrong folder. If `git push` shows `rejected` or an error, stop and ask the mentor. Do not use `--force`.

Git does not store empty folders. `data/`, `output/`, `src/` and `tests/` appear on GitHub only after they hold a file.

**Checkpoint.** Do not continue until `git log --oneline` shows your first commit and GitHub shows `.gitignore`.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> What is the difference between `git add`, `git commit` and `git push`? What does each one change, and where?

### Step 5. Create the virtual environment and select the interpreter

**Why this matters.** A virtual environment (venv) is a private copy of Python for one project, kept in the folder `.venv`. Without it, every project on your computer shares one Python, and installing something for one project can break another. Your own browser notebook used `!mamba install` inside a hidden environment, so you have not yet had to manage this yourself.

**VS Code concept: interpreter selection.** The *interpreter* is the Python that VS Code uses when it runs your code. You choose it with `Ctrl+Shift+P` > `Python: Select Interpreter`. The choice shows in the status bar (the blue strip at the bottom). If VS Code uses a different Python from the one you think, you get puzzling errors, such as a module that you installed being "missing".

**Do.**

1. In the terminal, in the project folder, run:

```
python -m venv .venv
```

(macOS/Linux: `python3 -m venv .venv`.) This takes some seconds and prints nothing if it works.

2. In VS Code, press `Ctrl+Shift+P`, type `Python: Select Interpreter`, press Enter. Choose the entry that shows `.venv` (the path ends with `.venv\Scripts\python.exe` on Windows, `.venv/bin/python` on macOS/Linux). VS Code may also pop up "We noticed a new environment". If so, choose **Yes**.
3. Close the terminal (click the bin icon) and open a new one: **Terminal > New Terminal**.

**Expected result.** The status bar at the bottom right of VS Code shows a Python version and `.venv`. In the new terminal, the prompt starts with `(.venv)`. If instead you see a red PowerShell error about running scripts, go back to Step 2 and use option 2 or 3. The program in this project uses only Python's standard library. You do not need to install any package. Do not run `pip install` for this project.

Check which Python you are using:

```
python -c "import sys; print(sys.executable)"
```

The printed path must contain `.venv`. (If you chose option 2 in Step 2, run `.venv\Scripts\python.exe -c "import sys; print(sys.executable)"` instead.)

**Checkpoint.** Do not continue until the printed path contains `.venv`, or until you have asked the mentor about the policy error.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> What does the selected interpreter decide, and how can you see which one VS Code is using right now?

### Step 6. Smoke test: run a first program from the project root

**Why this matters.** A smoke test is the smallest possible program. If it runs, your tools work together. If it does not, you know the problem is the setup, not your Day 3 code. This is also the place to learn three things that differ from a notebook.

**VS Code concept: Run button versus the terminal.** The **Run Python File** button (the triangle) types a run command into the terminal for you, using the selected interpreter. Typing `python src/main.py` yourself runs the same program. The button is quicker, but the terminal shows you exactly what is being run and from which folder. In a notebook cell, the variables stay in memory from cell to cell. In a project, every run starts empty, and each `.py` file is separate.

**VS Code concept: the Problems panel.** Open it with `Ctrl+Shift+M`. It lists mistakes that VS Code finds before you run, such as a missing bracket or an undefined name, with the file and line. A red wavy underline in the editor is the same message. Read it before you run.

**Why running from the project root matters, and what it does not fix.** Two different errors look alike, so keep them apart:

- `FileNotFoundError: ... 'data/sales_transactions.csv'`. The program looks for `data/...` starting from the folder you ran it from. Run it from the project root, and it finds the file. This is what the root fixes.
- `ModuleNotFoundError: No module named 'data_loader'`. This means Python could not find a file called `data_loader.py`. When you run `python src/main.py`, Python also looks inside `src/`. So the root does not matter here. The file must exist, be saved and be spelled right. Your notebook errors of this kind happened because the functions were never saved as `.py` files.

**Do.**

1. Create `src/main.py` (Explorer: right-click `src`, **New File**). Type exactly:

```python
print("Retail Sales Intelligence - Day 3")
print("Environment check successful.")
```

2. Save with `Ctrl+S`. (A dot on the file tab means "not saved".)
3. In the terminal, from the project root, run:

```
python src/main.py
```

**Expected result.**

```
Retail Sales Intelligence - Day 3
Environment check successful.
```

4. Also click the **Run Python File** button (the triangle at the top right of the editor). The same two lines appear in the terminal. Look at the terminal prompt: it shows which folder the program started from.

**What you just saw about the project root.** Your program will open data/sales_transactions.csv and write to output/. These are relative paths, counted from the folder the terminal is in, not from the folder of the .py file. When the finished program was run from a folder other than the project root, it gave FileNotFoundError: [Errno 2] No such file or directory: 'data/sales_transactions.csv'. Imports worked fine from there, as the explanation above says. In a notebook, every cell shares one memory, so a function defined in one cell is visible in another. In a VS Code project, each .py file is separate, and must be saved with the right name and imported.

| | Notebook cell | `python src/main.py` in the VS Code terminal | Run button |
|---|---|---|---|
| Memory between runs | Kept until you restart the kernel | Fresh start on every run | Fresh start on every run |
| Sharing code between files | Not needed, one memory | You must save files and `import` them | Same |
| Folder used for relative paths | The notebook's folder | The folder the terminal is in (the project root, if you follow this guide) | The folder shown in the terminal when it starts. Check the prompt |
| Order of execution | Any order you click | Top of the file to the bottom | Same |

**Commit.** Use the commit routine from Step 4 with the message `feat: add smoke test in src/main.py`. Expected result: as described under "The commit routine" in Step 4 (`1 file changed`, push ends with `main -> main`, then `nothing to commit, working tree clean`).

**Checkpoint.** Do not continue until the two lines print from the project root. If they do not: check the terminal is in the project root, the file is saved and is named `main.py`, and `python` works (Step 1).

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> In your own words: what is a relative path, and why does the folder you run from decide whether `data/sales_transactions.csv` is found? Which error shows up if you run from the wrong folder?

**Evidence E2 (part 1).** Select the terminal text, copy it, and paste it into a new file `evidence/e2_smoke_test.txt`. Add the output of `python --version` at the top. Commit it.

---

## Part 3. Understand the business problem, then design before coding

### Step 7. Read the scenario and write the requirements table **[AI OFF]**

**Why this matters.** Requirements say what the program must do and what it must not do. Without them you build something that works but is not what the store manager asked for, and you cannot tell when you are finished. Writing them in your own words shows whether you understand the problem.

**Do.**

1. Read handbook Step 4 (the business scenario) and Step 5 (the requirements table).
2. Create `README.md` in the project root. Start with the heading `# Retail Sales Intelligence` and then `## 2. Requirements and acceptance criteria`. (The handbook's README has 13 numbered headings; you will add the others in Step 23.)
3. Under heading 2, write your own requirements table with one row for each of these categories: Business problem, Input, Outputs, Core calculations, Validation, Constraints, Assumption for this exercise, Invalid-row policy, Target rule.
4. Write each row **in your own words**, from your understanding of the scenario. Do not paste the handbook's table. Do not ask AI to write it.

**What "done" looks like.** All nine rows are filled. Each row is something you could explain out loud without looking. Your wording differs from the handbook's wording.

**How you will be checked.** In the live session your mentor can ask you to explain any row and say what changes in the program if the row changes.

**Commit** (for example `docs: add requirements table in own words`).

**Checkpoint.** Do not continue until you can explain each row without reading it.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Pick one row of your table. What would change in the program if that rule changed?

### Step 8. Acceptance criteria, assumptions and open questions

**Why this matters.** Acceptance criteria are conditions you can check. They turn "it works" into "here is how I know". Assumptions record decisions you made, so the next person does not have to guess.

**Do.**

1. Handbook Step 6 lists 10 acceptance criteria and tells you to copy them into your README. Copy them under heading 2, below your requirements table.
2. Add `## 3. Assumptions and exclusions`. Write in your own words the assumption about a quantity of zero and about negative quantity (handbook Step 5 says to state it in README). Also write what is out of scope (the handbook lists tax, shipping, refunds and currency conversion).
3. Read handbook Step 7. Those client questions are for real client work. For this exercise, do not invent answers to them.

**Expected result.** README has headings 2 and 3 with the content above.

**Commit.**

**Checkpoint.** Do not continue until each acceptance criterion is something you could test with a command or a file you can open.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Pick two acceptance criteria. How would you check each one, using a command or a file you can open?

### Step 9. Data structures: one transaction and many transactions

**Why this matters.** A CSV file gives you everything as text. A program needs numbers for arithmetic and a named structure for each record. If you do not decide this before coding, you end up with scattered variables and wrong results, for example text added together instead of numbers added.

**Do.** Read handbook Step 8. In your README, add `## Solution approach` (you will move it into the right place in Step 23). Write two or three sentences in your own words saying how one transaction is represented, how many transactions are held, and why. **[AI OFF]**

**Expected result.** Your notes use the words dictionary and list correctly and mention a field by name (for example `quantity`).

**Checkpoint.** Do not continue until you can explain, without notes, what a dictionary is and what a list is in this project.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> How would you get the product name out of one transaction? How would you get the third transaction out of the whole collection?

### Step 10. Write the pseudocode in your own words **[AI OFF]**

**Why this matters.** Pseudocode is the plan in plain words. A mistake in a plan is cheap to fix. The same mistake found after 150 lines of code is expensive. Without a plan you start typing and discover the design by accident.

**Do.**

1. Read the handbook's pseudocode in Step 9. Close it.
2. Under `## Solution approach` in README, write the pseudocode for the whole program in your own words. Use the program's real steps. Keep the idea "for each row, keep its row number".
3. Add 2 or 3 sentences answering the handbook's checkpoint question: what happens when a row is invalid, and why does the program continue instead of stopping at the first bad row?

**What "done" looks like.** The pseudocode is complete from "read the input" to "display a completion message". It is not a copy of the handbook's text. You can follow it with your finger and explain each line.

**How you will be checked.** The mentor will compare your pseudocode with your final code and ask you to walk through it.

**Commit.**

**Checkpoint.** Do not continue until you can explain what happens to an invalid row.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Point to the line in your pseudocode that decides what happens to a bad row. What would happen to the program if that line were missing?

### Step 11. Practice exercises (handbook Steps 10 to 13) **[AI OFF]**

**Why this matters.** These four exercises train one skill each: a function, a loop, a dictionary and an exception. The main program uses all four. If you meet each one alone first, an error in the main program is easier to find, because you already know the piece.

These four small exercises prepare you for the main program. Do each one yourself, without AI and without copying a solution. Each is a new file in the project root, run with `python <file>` from the project root.

| File | Task (handbook step) | What "done" looks like |
|---|---|---|
| `practice_functions.py` | Step 10: write `calculate_revenue(quantity, unit_price)`. Call it with 3 and 25.0, and print the result. Call it with 0 and 25.0 | It prints `75.0`, then `0.0` (zero revenue). A comment in the file answers "why is returning a value more reusable than printing inside the function?" |
| `practice_loops.py` | Step 11: make a list with 100, 250 and 50. Use a `for` loop to total it (no pre-calculated answer). Calculate the average as total divided by the count. Add an empty-list check so there is no division by zero | The total prints as `400.0`. The average is correct. With an empty list, no error occurs |
| `practice_dicts.py` | Step 12: use a dictionary of product totals. Add a second Notebook transaction with revenue 250 and a Pen transaction with revenue 200, updating the dictionary with the pattern in the handbook | Notebook totals 750 and Pen totals 200. A comment answers "why is a dictionary suitable for grouping revenue by product?" |
| `practice_exceptions.py` | Step 13: put `"10"`, then `"ten"`, then `"-2"` into `raw_quantity` and run the program each time. Catch only the expected exception. | `"10"` converts. `"ten"` prints a useful message. `"-2"` converts without error, and your own check rejects it. A comment answers "what is the difference between a conversion error and a business-rule validation error?" |

Rules for these four: write the comments with the answers in your own words; do not use a broad `except:` that hides unknown errors.

**How you will be checked.** The mentor can ask you to re-write any of these from a blank file in the live session.

**Commit** after each file (for example `feat: practice_functions exercise`).

**Checkpoint.** Do not continue until all four run and you have written the answers in the comments.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Which exercise was hardest? What error did you meet, and how did you find its cause?

---

## Part 4. Build the application

### Step 12. Create the training CSV

**Why this matters.** This file is the input of the whole program. Every later number comes from it. One spelling mistake in a header name (for example `unit_Price`) causes a `KeyError` in code that is correct.

**Do.** Create `data/sales_transactions.csv`. Type exactly this. No spaces around commas, no blank lines before the header:

```
transaction_id,date,product,quantity,unit_price
T001,2026-11-17,Notebook,10,50
T002,2026-11-17,Pen,20,10
T003,2026-11-18,Notebook,5,50
T004,2026-11-18,Folder,8,25
T005,2026-11-18,Pen,12,10
```

Save it.

**Expected result.** Run `Get-Content data/sales_transactions.csv` (macOS/Linux: `cat data/sales_transactions.csv`). The header and five data rows appear. The VS Code Explorer shows the full name `sales_transactions.csv` (not `sales_transactions.csv.txt`).

**Commit** (`feat: add training CSV`).

**Checkpoint.** Do not continue until you count exactly 5 data rows under the header. From now on, do not change this file. (`git status` will warn you if you do.)

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> How many lines does the file have including the header, and what does each line stand for?

### Step 13. Read the CSV: `src/data_loader.py`

**Why this matters.** A module is one `.py` file with one job. This one only reads the file. Keeping jobs apart lets you test each piece alone. Without that, one long script is hard to test and hard to fix.

The `if __name__ == "__main__":` block is code that runs only when you run this file directly, not when another file imports it. That is why you can use it as a temporary test and then remove it.

**Do.** Type this into `src/data_loader.py`. Type it yourself, line by line, rather than pasting.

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

Now add this temporary test at the bottom of the same file:

```python
if __name__ == "__main__":
    records = load_csv("data/sales_transactions.csv")
    print("Rows loaded:", len(records))
    print(records[0])
```

From the project root run:

```
python src/data_loader.py
```

**Expected result.**

```
Rows loaded: 5
{'transaction_id': 'T001', 'date': '2026-11-17', 'product': 'Notebook', 'quantity': '10', 'unit_price': '50'}
```

Notice that `'10'` and `'50'` are text (in quotes). Make sure you can say why that matters before doing arithmetic.

Now remove the temporary `if __name__ == "__main__":` block (or move it to your notes) and save.

**Be ready to explain** (handbook): what `csv.DictReader` does, what `open()` does, what the `with` block does, what `append()` does and what `return` does. Do not write answers here. You are checked in the live session.

**Commit** (`feat: add CSV loader`).

**Checkpoint.** Do not continue until you see `Rows loaded: 5` and have removed the test block.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Why do the values print with quotes, for example `'10'`? What must happen before you can multiply that value?

### Step 14. Validate and convert each row: `src/data_validator.py`

**Why this matters.** Data from outside your program cannot be trusted. A validator is the gate: it checks each row, converts text to numbers, and refuses bad rows with a reason. Without it, one bad value crashes the program, or worse, produces a wrong total that nobody notices.

**Do.** Type this into `src/data_validator.py`:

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

Read it line by line. Then test it yourself. Write a temporary test block at the bottom of the file (`if __name__ == "__main__":`). The block is your own code. Use a row dictionary, call `validate_transaction`, and print the result or the error message. Run `python src/data_validator.py` from the project root for each check:

| Check | Row change | Expected result |
|---|---|---|
| 1 | quantity `"4"`, unit_price `"12.5"`, other fields valid | Prints a dictionary with `quantity` 4 (a number, not text) and `unit_price` 12.5 |
| 2 | quantity `"four"` | Error message: `Quantity must be a whole number` |
| 3 | quantity `"-4"` | Error message: `Quantity cannot be negative` |
| 4 | date `"18-11-2026"` | Error message: `Date must use YYYY-MM-DD format` |
| 5 | product blank (`""`) | Error message: `Missing required field: product` |

Then remove the test block and save.

**Checkpoint.** Do not continue until all five checks give the expected result and the test block is removed.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Why does the conversion of `"-4"` to a number succeed, while the row is still rejected? Which line of the validator does that?

**Commit** (`feat: add row validator`).

### Step 15. Calculate the metrics: `src/sales_calculator.py`

**Why this matters.** The calculator takes clean transactions and produces the numbers the manager wants. It is a separate module so you can test it with two invented transactions, without any file. The hand calculation is your independent check. If code and hand disagree, one of them is wrong, and you learn which.

**Do.** Type this into `src/sales_calculator.py`:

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

Now do a small manual test with two transaction dictionaries that you invent (use the dictionary shape from handbook Step 8). **First** work out the expected summary and product totals on paper. Write your expected numbers down. **Then** call both functions in a temporary `if __name__ == "__main__":` block and print the results. They must match your hand calculation. If they do not, find out which one is wrong. Then remove the temporary block.

**Expected result.** Your printed total revenue, total units, average and per-product totals equal your hand-calculated numbers.

**Evidence (E3 part).** Keep your hand calculation (a photo or typed working). You will paste it into `tests/test_cases.md` in Step 21.

**Commit** (`feat: add sales calculator`).

**Checkpoint.** Do not continue until the program output matches your hand calculation.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Did your hand total and the program total match? If not, which one was wrong, and how did you decide?

### Step 16. Generate the reports: `src/report_generator.py`

**Why this matters.** The reports are the product the manager actually sees. This module writes them. The code creates the `output/` folder itself if it is missing. The line-break detail in this step matters because one wrong character turns a seven-line report into one unreadable line, and the program still reports no error.

**Do.** Type this into `src/report_generator.py`. Look at `write_summary`. Every line ends with a **single** `\n`. This differs from the handbook, which prints `\\n` (see 0.3).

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

You will run these functions in Step 17 through `main.py`.

**Expected result.** The file is saved. Search the file for `\\n` (`Ctrl+F`): it must find nothing.

**Commit** (`feat: add report writers`).

**Checkpoint.** Do not continue until `Ctrl+F` for `\\n` finds no match in `report_generator.py`.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> What is the difference between a line break in a file and the two characters backslash and n written as text?

### Step 17. Connect everything in `src/main.py` and run it

**Why this matters.** `main.py` is the conductor. It does not do the work. It calls the other modules in order. Its `import` lines tell Python which file and which function to bring in. `from data_loader import load_csv` means: find `data_loader.py`, and take the function `load_csv` from it. If that file is missing, misspelled or unsaved, you get `ModuleNotFoundError`.

This is the first full run, so it is also the first time all your files must agree with each other: names, folders and paths.

**Do (hand calculation first).** Before you run the program, work out on paper, from the 5 CSV rows, the total revenue, the total units, the average transaction value and the revenue per product. Write the working down. Do not read the expected table below until you have done this. **This is E3 evidence, so keep your working.**

Then replace the smoke test in `src/main.py` with this code. Type it yourself and read how each module is connected:

```python
from pathlib import Path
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

Run from the project root:

```
python src/main.py
```

**Expected console output.** (The console shows only the number of valid rows, the number of rejected rows and the total revenue. Units, average, per-product figures and target status are in the files.)

```
Processing completed.
Valid rows: 5
Rejected rows: 0
Total revenue: 1270.00
Reports saved in the output folder.
```

**Expected result for the clean dataset (corrected values, not the handbook's table):**

| Metric | Correct value |
|---|---|
| Valid transactions | 5 |
| Rejected transactions | 0 |
| Total units sold | 55 |
| Total revenue | **1,270.00** (handbook says 1,250.00, which is wrong) |
| Average transaction value | **254.00** (handbook says 250.00, which is wrong) |
| Notebook revenue | 750.00 |
| Pen revenue | 320.00 |
| Folder revenue | 200.00 |
| Target status for target 1,000 | TARGET ACHIEVED |

Your hand calculation should agree with the corrected values. If it does not, find your arithmetic error. Do not change the program. If your hand calculation agrees with the handbook's 1,250.00 rather than 1,270.00, re-add the five revenues (quantity times price for each row).

**Expected files.** A folder `output/` now contains three files. Open each in VS Code:

`output/sales_summary.txt` has **seven separate lines**:

```
RETAIL SALES SUMMARY
Valid transactions: 5
Total units sold: 55
Total revenue: 1270.00
Average transaction value: 254.00
Revenue target: 1000.00
Target status: TARGET ACHIEVED
```

`output/product_revenue.csv`:

```
product,revenue
Folder,200.00
Notebook,750.00
Pen,320.00
```

`output/rejected_rows.csv` has only the header line (no data rows), because nothing was rejected:

```
row_number,reason
```

If `sales_summary.txt` shows as one long line with `\n` inside the text, you have `\\n` somewhere in `report_generator.py`. Go back to Step 16. (This is the handbook error described in 0.3.)

**Evidence E2 (part 2).** Copy the console output into `evidence/e2_clean_run.txt` and commit it. Add a screenshot of the three output files open in VS Code if you can.

**Commit** (`feat: wire main.py and generate reports`). The `output/` files are committed too.

**Checkpoint.** Do not continue until the console output and the files match the table. Run `git status` and confirm `data/sales_transactions.csv` is not listed as modified.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Pick one `import` line in `main.py`. Which file does it need, where must that file be, and which error appears if it is missing?

### Step 18. Make the revenue target configurable with `--target` **[AI OFF]**

**Why this matters.** At the moment, changing the target means editing the code. A command-line option lets a user change the target without touching the code. This is how real tools take their settings. It is also a place where you must check input (a negative target makes no sense).

**First, observe the current behaviour.** The handbook's `main.py` has the target fixed in the code. Run:

```
python src/main.py --target 500
```

**Expected result now.** The program ignores the flag. It prints the same five lines as before, with `Total revenue: 1270.00`. Nothing says `--target` was seen. This is the problem you will fix.

**Do (your task).**

1. Read the official documentation for Python's `argparse` module (docs.python.org/3/library/argparse.html).
2. Change the program so that `--target` can be given on the command line. If it is not given, the default is `1000.0`. A negative target must be refused with a clear message, not a traceback.
3. Write the implementation yourself. Do not paste an AI-generated implementation.
4. Add to README (heading 7, "How to run") at least two example commands: one that uses the default target and one that uses a custom target.

**What "done" looks like.**

- `python src/main.py` still gives `TARGET ACHIEVED` in `output/sales_summary.txt` and `Revenue target: 1000.00` for the clean dataset.
- `python src/main.py --target 2000` writes `Revenue target: 2000.00` and `TARGET NOT ACHIEVED`.
- A negative target (for example `--target -5`) gives a clear message and no traceback.
- The flag is read in `main.py` and used when writing the summary. Everything else is unchanged.

**How you will be checked.** In the live session, the mentor can ask you to add or change a command-line option without AI, and to explain every line you wrote.

**Commit** (`feat: add --target option using argparse`). If you used AI for any part of this, follow the before and after commit rule in Part 6.

**Checkpoint.** Do not continue until the three runs above behave as described.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> In your own words and without code: what happens between typing `python src/main.py --target 2000` and the program using 2000?

### Step 19. Handle a missing input file **[AI OFF]**

**Why this matters.** A user who sees a traceback does not know what to do. A short clear message does. But a handler that catches every error and carries on hides real bugs. So you catch only the error you expect, and you say what went wrong.

**Do.**

1. In the VS Code Explorer, rename `data/sales_transactions.csv` to `data/sales_transactions.csv.bak` (press `F2` on the file).
2. Run `python src/main.py`.
3. Read the error. Then in PowerShell run `echo $LASTEXITCODE` (macOS/Linux: `echo $?`).

**Expected result before your fix.** A traceback. The last line is:

```
FileNotFoundError: [Errno 2] No such file or directory: 'data/sales_transactions.csv'
```

The exit code is `1`. No `output/` files are written by this run. (The path lines in the middle will show your computer's folders.)

4. **Your task.** Improve the program so that it prints a clear message such as `Input file not found: ...` (with the file name) and ends without a traceback. Use a handler for the specific `FileNotFoundError` only. Do not catch every possible exception and carry on silently. Write it yourself.
5. Rename the file back to `sales_transactions.csv`. Run the program again. It must work as in Step 17.

**What "done" looks like.** With the file missing, you see your message and no traceback. With the file restored, the normal output returns. `git status` does not show `data/sales_transactions.csv` as modified or deleted.

**How you will be checked.** The mentor can ask you to explain why the handler names one exception and what would go wrong with a broad `except:`.

**Commit** (`feat: handle missing input file`).

**Checkpoint.** Do not continue until the file is restored (check with `git status`) and the normal run works again.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Why catch `FileNotFoundError` specifically, instead of every possible error?

---

## Part 5. Test, document and submit

### Step 20. Create the test dataset **[AI OFF for the file contents]**

**Why this matters.** A test file with deliberately bad rows shows whether your validator really rejects them. It is a separate file, so your good training data is never damaged.

**Do.**

1. Create `data/sales_transactions_test.csv`. Do not change the training file. The first line is the same header as in the training file.
2. Take the seven example rows (T101 to T107) from the table in handbook Step 22. Type them under the header. They cover a valid row, an invalid quantity, a negative quantity, a negative price, an invalid date, a blank product and a zero quantity.
3. To run against the test file, temporarily change `input_path` in `src/main.py` to `data/sales_transactions_test.csv`. Run `python src/main.py`.

**Expected console output for that file** (this is for the exact seven rows from the handbook, in that order):

```
Processing completed.
Valid rows: 2
Rejected rows: 5
Total revenue: 200.00
Reports saved in the output folder.
```

`output/rejected_rows.csv` should be:

```
row_number,reason
3,Quantity must be a whole number
4,Quantity cannot be negative
5,Unit price cannot be negative
6,Date must use YYYY-MM-DD format
7,Missing required field: product
```

The row numbers are CSV line numbers. The header is line 1, so T101 is line 2. T107 (zero quantity) is accepted, so it is one of the 2 valid rows, together with T101. The summary shows 2 transactions, 2 units, revenue 200.00, average 100.00, and `TARGET NOT ACHIEVED` at the default target. `product_revenue.csv` shows `Book,200.00` and `Folder,0.00`.

If you want to test one case on its own, make a copy of the test file with only the header and one row. A single bad row in the file is on CSV line 2, so its row number in `rejected_rows.csv` is `2`.

4. **Put `input_path` back** to `data/sales_transactions.csv` and rerun the clean dataset, so `output/` shows the clean run again. Run `git diff src/main.py` and make sure the test path is not in the change you are about to commit.

**Commit** (`test: add deliberate test dataset`).

**Checkpoint.** Do not continue until your results match the expected ones above, or you can explain every difference.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> In VS Code, how do you find the row that `rejected_rows.csv` calls row 5? (Hint: think about what the header counts as.)

### Step 21. Record the test results in `tests/test_cases.md` (E3)

**Why this matters.** A test is a written question with a written answer. You decide the expected result **before** you run, then compare. If you only look at what the program printed and call it correct, you are not testing. You are agreeing with the program.

**Do.** Create `tests/test_cases.md`. Use a table like this. The "Expected result" column is what *should* happen according to the business rules. Write it from the requirements before you run each test. Write the actual result after.

| Test ID | Test | Expected result | Actual result | Pass? |
|---|---|---|---|---|
| T01 | Run supplied clean dataset | 5 valid, 0 rejected, **revenue 1270** (average 254.00) | Fill in | Fill in |
| T02 | Invalid quantity text | Row rejected with clear reason | Fill in | Fill in |
| T03 | Negative quantity | Row rejected | Fill in | Fill in |
| T04 | Negative unit price | Row rejected | Fill in | Fill in |
| T05 | Invalid date format | Row rejected | Fill in | Fill in |
| T06 | Blank product | Row rejected | Fill in | Fill in |
| T07 | Zero quantity | Accepted with zero revenue | Fill in | Fill in |
| T08 | Target exactly equals revenue | Target achieved | Fill in | Fill in |
| T09 | Target above revenue | Target not achieved | Fill in | Fill in |
| T10 | Missing input file | Clear error; no unhandled traceback | Fill in | Fill in |
| T11 | Empty CSV with headers only | Zero totals; average 0; reports created | Fill in | Fill in |

Note T01: the handbook says 1250. The correct value is 1270 (see 0.3). Use 1270.

**How to run the harder ones.**

- **T01 to T07:** the clean dataset and the test file from Step 20.
- **T08 and T09:** use your `--target` option on the clean dataset. For T08, choose a target equal to your hand-calculated total revenue. For T09, choose a target above it. Expected: T08 is `TARGET ACHIEVED`, T09 is `TARGET NOT ACHIEVED`. (These two expected results come from the target rule in the handbook. The mentor has not run them with your code, because `--target` is your own code.)
- **T10:** rename the CSV as in Step 19. Expected: your clear message and no traceback. Restore the file.
- **T11:** create `data/sales_transactions_empty.csv` that has only the header line. Temporarily point `input_path` at it. Expected: the console shows `Valid rows: 0`, `Rejected rows: 0`, `Total revenue: 0.00`. All three report files are created. The summary shows 0 transactions, 0 units, revenue 0.00, average 0.00 and `TARGET NOT ACHIEVED`. There is no crash from dividing by zero. Put `input_path` back afterwards.

**Hand-calculated value (required).** In `tests/test_cases.md`, include at least one value that you calculated by hand *before* running the program. Show the working, for example the line-by-line multiplication and the sum. Use your Step 15 and Step 17 calculations. State beside it whether the program agreed.

**If a test fails.** Do not change the Expected column to match. Follow the debug sequence in Part 7, then record the cause and the fix under the table (what was wrong, what you changed, which tests you reran).

**Rule from the handbook:** a test is not complete because the program ran. It is complete when the actual result is compared with the expected result and any difference is investigated.

**Evidence E2 (part 3).** Copy the terminal output for the T10 run into `evidence/e2_missing_file.txt`.

**Commit** (`test: record T01-T11 expected and actual results`).

**Checkpoint.** Do not continue until all eleven rows have an actual result, and any failure is investigated and explained.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Pick one test. What did you expect before you ran it, what did you get, and if they differed, how did you decide which one was wrong?

### Step 22. Check the source file is unchanged

**Why this matters.** The original CSV is the source of truth. Your program must read it and never change it. Git can show you at once if a file changed.

**VS Code concept: Source Control, again.** A changed file has an `M` next to it in the Explorer and in the Source Control panel. Clicking it shows the change.

Run `git status`. The file `data/sales_transactions.csv` must not appear as modified. If it does, run `git diff data/sales_transactions.csv`, work out what changed, and restore it from your last commit with `git restore data/sales_transactions.csv`. (This command discards your uncommitted change to that one file. Be sure that is what you want.)

**Expected result.** `git status` does not list the training CSV.

**Checkpoint.** Do not continue until the training CSV is unchanged.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> What does it tell you when `git status` does not list the training CSV? What would you do if it listed it as modified?

### Step 23. Write the README (E4) **[AI OFF for the prose]**

**Why this matters.** The README is the project's front door. If someone cannot run your program from the README alone, the project is not finished. Writing it also shows you what you understand and what you are unsure about.

**Do.** Complete `README.md` using the handbook's 13 headings. Write every section in your own words.

```
# Retail Sales Intelligence
## 1. Problem statement
## 2. Requirements and acceptance criteria
## 3. Assumptions and exclusions
## 4. Project structure
## 5. Environment and Python version
## 6. Setup instructions
## 7. How to run
## 8. Input CSV format
## 9. Output files
## 10. Validation and rejected-row policy
## 11. Test cases and results
## 12. Known limitations
## 13. Future improvements
```

Headings 2 and 3 already exist from Steps 7 and 8. Your pseudocode ("Solution approach") from Step 10 belongs in this README too. Place it where it fits best and keep your own wording.

**What "done" looks like.**

- Another person can follow your README on a new computer, from a fresh clone, without asking you anything. It says which Python version, how to run the program from the project root with the default target and with `--target`, what the CSV looks like and what the three output files contain.
- Your Known limitations (12) are things you actually found in your own program. Name at least one. This feeds the last item of the Step 28 self-check.
- Section 11 refers to `tests/test_cases.md`.

**How you will be checked.** The mentor will follow your README on a clean copy (the fresh clone in Step 25).

**Commit** (`docs: complete README`).

**Checkpoint.** Do not continue until every heading has real content (no placeholders).

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> If a stranger had only your README, which step would they most likely get stuck on, and why?

### Step 24. Keep the AI Interaction Log up to date (E5)

**Why this matters.** The log is an honest record of how you used AI. Its value is that it is true. An attempt written after seeing the answer is not an attempt. It makes the whole log worthless.

You do this throughout the day, not at the end. Create `AI_INTERACTION_LOG.md` the first time you consider using AI. Part 6 explains the rules. The handbook's format for each entry (copy these headings for every entry) is:

```
# AI Interaction Log - Day 3

## Task / question
## My understanding before using AI
## My independent attempt
## Prompt sent to AI
## AI response or concise faithful summary
## What I accepted
## What I rejected or changed, and why
## How I tested the suggestion
## What I can now explain or reproduce without AI
## Remaining questions
```

Use one block of these headings (or the same headings repeated) for each meaningful use of AI. If you used no AI for a stage, you can write one line such as "No AI used for Steps 7 to 11".

**What "done" looks like.**

- Every entry has your independent attempt written **before** the AI prompt. Never fill in the attempt after seeing the answer.
- The AI response is a faithful summary of what the AI said.
- "What I accepted" and "What I rejected or changed" are your own judgements and are not empty.
- The entries match your commits: each "AI-assisted" commit has an entry and each entry has a matching commit.

**How you will be checked.** The mentor will read the log next to your commit history and may ask you to reproduce an accepted suggestion without AI.

**Commit** the log along with the work it describes.

**Checkpoint.** Do not continue until you have read each entry and are sure it is truthful and complete.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> For your most recent AI use, which part did you do yourself first, and where is that written in the log?

### Step 25. Submit: push, then prove a fresh clone works (E1, E2)

**Why this matters.** A fresh clone is a copy made from GitHub only. If your program runs there, then nothing depends on a file that is only on your own computer. If it fails, you forgot to commit something, or your README is incomplete. You want to find that out now, not in front of the mentor.

**Do.**

1. Run:

```
git status
git add .
git commit -m "docs: final Day 3 submission"
git push
```

**Expected result.** As described under "The commit routine" in Step 4. If you have no new changes, `git commit` says `nothing to commit, working tree clean`. That is fine here.

2. Show your history with dates and messages:

```
git log --format="%h %ad %s" --date=iso
```

Copy the output into `evidence/e1_git_log.txt` and commit it. (The log you see before this commit is the evidence. It does not need to list its own commit.)

3. **Fresh clone test.** Open a terminal **outside** your project and outside your existing repo. For example, from your Desktop. Run:

```
git clone <your repository URL> day3-fresh-clone-check
cd day3-fresh-clone-check
```

(Option A: the clone contains the whole repo, so also run `cd day-03-retail-sales-intelligence`.)

4. In the clone, if an `output/` folder exists, delete it, so you see the program recreate it. (This is the clone, not your working project.)
5. Run the documented command from your README, for example `python src/main.py`. The clone has no `.venv`, which is fine, because the project needs no packages.

**Expected result.** The program prints the five clean-run lines from Step 17 (valid 5, rejected 0, total revenue 1270.00). It recreates `output/sales_summary.txt`, `output/product_revenue.csv` and `output/rejected_rows.csv`. If it fails, your README is incomplete or a file is not committed. Fix it in your working project, commit, push and repeat.

6. Record this: either save the terminal output to `evidence/e2_fresh_clone.txt`, or make a short screen recording (a minute or two) that shows the `git clone`, the run and the output files. Windows: `Win+Alt+R` starts the Xbox Game Bar recording for the active window. macOS: `Shift+Cmd+5`. Any screen recorder is fine.

7. In `evidence/evidence_index.md`, list each evidence item (E1 to E9), the file name or link, and the date.

**Checkpoint.** Do not continue until the fresh clone runs the documented command and creates the three report files.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Name one thing your working folder has that a fresh clone does not have. Why is it fine that it is missing?

### Step 26. Record your walkthrough (E7) **[AI OFF]**

**Why this matters.** Explaining your code aloud shows you where you do not understand it. Saying "and then this happens" without knowing why is a gap, and it is better to find it now than in the live session.

**Do.** Record a screen and voice walkthrough of **5 to 10 minutes**.

1. Pick one row of `data/sales_transactions.csv`.
2. Follow that single row through your code. Show the real code on screen at each point. Say what the row looks like at each point, which function handles it, and what happens to it. Start where the file is read and end where the row's numbers appear in the final report files.
3. Speak in your own words. Do not read from an AI explanation or from a script someone else wrote. You may look at your own code and your own notes.
4. Upload the recording to the place your mentor named in 0.2 and add the link to `evidence/evidence_index.md`.

**What "done" looks like.** It is 5 to 10 minutes. You show the code on screen. You name each function the row passes through and what the row looks like in each. It ends at the report files.

**How you will be checked.** The mentor will watch it and then ask follow-up questions in the live session.

**Checkpoint.** Do not continue until the recording is uploaded and linked.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Which part of your walkthrough were you least sure about, and what will you do about it?

---

## Part 6. Using AI in VS Code responsibly today

You may use AI for explanations, hints, debugging help and review. You stay responsible for the design, the code, the validation and the result. These rules apply whatever AI tool you use.

### 6.1 The rules

1. **Attempt first.** Try it yourself, and write what you tried in the log (the "My independent attempt" heading) **before** you ask AI. Never write the attempt after seeing the answer.
2. **Ask for hints and explanations, not full solutions.** Good questions: "What does this error mean?", "What should I check next?", "Explain this line", "What is the difference between X and Y?" Not good: "Write the argparse code", "Write the whole validator", "Write my README".
3. **No complete solution before your own attempt.** If an AI tool gives you a full solution anyway, do not paste it into your project. Close it, write your own version from what you understand, and log the interaction honestly.
4. **Do not paste secrets or personal data.** No passwords, tokens, API keys, client data or private material in prompts or files.
5. **Test every suggestion.** Check it against the expected values. Do not trust it because it sounds right. Watch for the two handbook errors in 0.3: an AI that has read the handbook may repeat the 1,250.00 figure.
6. **Log every meaningful interaction** in `AI_INTERACTION_LOG.md` (Step 24).

### 6.2 Which steps are AI OFF

During the steps marked **[AI OFF]**, turn the AI off, so that it cannot suggest or write for you:

- Steps 7 to 11: requirements, assumptions, pseudocode and practice exercises
- Step 18 (`--target`) and Step 19 (missing-file handling)
- Step 20 (test file contents), Step 23 (README prose), Step 26 (walkthrough)
- Your reflection, your answers in the log, your checkpoint-question answers and the Step 28 self-check

In the other steps, you may use AI for explanations and hints *after* your own attempt. In those steps, typing the handbook's code yourself is still the task. You can ask AI to explain a line you typed.

**How to turn the AI off in VS Code (generic).**

1. *Inline suggestions (grey "ghost text" that appears as you type):* open **File > Preferences > Settings**, search for `inline suggest`, and untick **Editor > Inline Suggest: Enabled**. To test: type `def ` in a Python file. No grey suggestion should appear. Delete the test line.
2. *Chat and agent panels:* close the chat panel. To switch an AI extension off completely for this project: open Extensions (`Ctrl+Shift+X`), click the extension's gear icon and choose **Disable (Workspace)**. Switch it on again when AI is allowed.
3. The extension-specific shortcut or status-bar icon for turning off suggestions: `[TO BE CONFIRMED once the mentor knows which AI extension you use]`.

### 6.3 The commit-before-and-after rule (E1)

Every time AI changes your code (a suggestion you accept, a chat answer you apply, or an agent that edits files), make two commits:

1. **Before** you apply it: `git add .` and `git commit -m "before AI: <what you are about to ask for>"`. Expected result: as in "The commit routine" in Step 4. If you have nothing new to commit, `git commit` says `nothing to commit, working tree clean`, which is the correct state.
2. Apply the change. In VS Code, open **Source Control** (`Ctrl+Shift+G`) and click each changed file to see the exact lines that changed. Read every changed line. Test.
3. **After:** `git add .` and `git commit -m "AI-assisted: <what changed and what you checked>"`. The words `AI-assisted` must be in this message. Expected result: as in "The commit routine" in Step 4. Then `git log --oneline` shows the `before AI` commit directly below the `AI-assisted` commit.

The difference between the two commits shows what the AI changed. Do not use an agent mode that changes many files without you checking each change. If you cannot explain a changed line, undo it with `git restore <file>` (this discards the uncommitted change) or rewrite it yourself.

### 6.4 Export your AI history for the day (E6)

At the end of the day, export or capture the conversation history from the AI tool you used, to show what you asked and what it replied. The way to do this depends on the tool.

- **`[TO BE CONFIRMED]`**: the exact export steps for your AI extension or IDE (for example a built-in "export chat" command, a "share" link, or copying the chat text). The mentor will fill these in once your tool is known.
- **Until then, the fallback is:** copy the conversation text into `evidence/ai_chat_export_day3.md`, or take screenshots that show the messages with dates. Or give a share link if the tool offers one. Put what you used in `evidence/evidence_index.md`.
- If you used no AI at all today, write that in `evidence/evidence_index.md`.

---

## Part 7. When something fails

### 7.1 Read a traceback in VS Code

A traceback is the error report Python prints. **Read it from the bottom up.**

```
Traceback (most recent call last):
  File "...\src\main.py", line 42, in <module>
    run_application()
  File "...\src\main.py", line 13, in run_application
    raw_rows = load_csv(input_path)
  File "...\src\data_loader.py", line 6, in load_csv
    with open(file_path, mode="r", ...) as file:
FileNotFoundError: [Errno 2] No such file or directory: 'data/sales_transactions.csv'
```

1. **Last line:** the error type and message. Here `FileNotFoundError`, and the file name that was not found.
2. **The line above it:** where the program stopped (file and line number).
3. **The lines above that:** how the program got there (each function call, the newest at the bottom).

In the VS Code terminal, `Ctrl+Click` on a `File "...", line N` path jumps to that line. The **Problems** panel (`Ctrl+Shift+M`) lists errors VS Code finds before you run.

### 7.2 The debug sequence (handbook Step 24)

1. Reproduce the problem with the same input.
2. Read the full error message and identify the file and line number.
3. Check the raw input value before conversion.
4. Check the value after conversion and validation.
5. Check the calculation independently with a hand calculation.
6. Make one focused change at a time.
7. Run the failing test again and then rerun the previously passing tests.
8. Record the cause and fix in your learning notes.

Two ways to look at values: add a temporary `print(...)` (remove it after), or use the debugger: click to the left of a line number to set a breakpoint (a red dot), press `F5` and choose **Python File**, and use `F10` to step over a line. The **Variables** panel shows values. If the debugger cannot find `data/`, check which folder it started in, as in Step 6.

### 7.3 Errors you have already met, and what to check

| Error | Typical cause in this project | What to check |
|---|---|---|
| `ModuleNotFoundError: No module named 'data_loader'` | The file `src/data_loader.py` does not exist, is misspelled, is in the wrong folder, or is not saved (a dot on the tab). Or the name in `import` differs from the file name. Also, a file you named after a standard module (for example `csv.py`) hides the real one. | In the terminal run `Get-ChildItem src` (macOS/Linux: `ls src`). Compare each file name with the `from ... import` lines. Names are lower case with underscores. Press `Ctrl+S` on every file. There is no package to install. This project needs none, so do not run `pip install` to fix this error |
| `FileNotFoundError: ... 'data/sales_transactions.csv'` | You ran the program from a folder that is not the project root, or the CSV is missing or misnamed (on Windows, File Explorer can hide a `.txt` extension, but the VS Code Explorer shows the real name) | Run `Get-Location` (macOS/Linux: `pwd`) and check it ends in `day-03-retail-sales-intelligence`. Run `Get-ChildItem data`. Check the exact spelling |
| `IndentationError` (for example `expected an indented block` or `unexpected indent`) | Lines inside a function, loop, `if` or `try` are not indented, or the indentation is uneven or mixes tabs and spaces. Often caused by pasting code | Look at the line number in the message and the lines around it. Use 4 spaces for each level. The bottom right of VS Code shows `Spaces: 4`. To fix the file's indentation: `Ctrl+Shift+P`, `Convert Indentation to Spaces` |
| `NameError: name 'x' is not defined` | A spelling difference (`Total_revenue` vs `total_revenue`), a name used before it is created, or a function from another file that you forgot to import. In a notebook a variable from another cell was visible. In a project it is not | Check the spelling and capitals in the message against where the name is created. Check the `import` lines at the top of the file |

Other errors you may meet (see Day 1 and 2 handbook, section 5.10): `SyntaxError` (look at the line before the one named, for a missing bracket or colon), `KeyError` (a CSV column name is spelled differently from the key in your code), `TypeError`, `ValueError`, `ZeroDivisionError`.

### 7.4 Tell the mentor early

If you are stuck after a real attempt and one pass through the debug sequence, write down: the exact error text, the command you ran, your terminal folder, and what you already tried. Send that to your mentor. A well-written stuck report is a good result.

---

## Part 8. Before the live session

### Step 27. Export your AI chat or agent history (E6)

**Why this matters.** The AI history shows what you asked and what you were told. It is evidence of your judgement as well as your work. A history with only polite requests for finished code shows something different from one that asks for hints.

Follow section 6.4. Method for your tool: **TO BE CONFIRMED**. Put the export in `evidence/` and list it in `evidence/evidence_index.md`. Commit and push.

**Checkpoint.** Do not continue until the export (or your note that you used no AI) is in `evidence/` and listed.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Looking at your AI history: which prompt helped you most, and which one came too close to asking for a finished solution?

### Step 28. Final checklist and the "ready for the live no-AI session" self-check (E8)

**Why this matters.** The live session will ask you to work without AI. The self-check is your chance to find the gaps now. "Not yet" is a useful answer. A false "Yes" only moves the surprise to the live session.

**Part 1: submission checklist** (handbook Step 28). Tick each one in `evidence/self_check.md` by writing the item and `Yes` or `No`:

- [ ] Project folder contains the required source files.
- [ ] Original training CSV is unchanged.
- [ ] Application runs from the project root using the documented commands.
- [ ] Summary report, product report and rejected-row report are generated.
- [ ] All required tests (T01 to T11) have expected and actual results recorded, with the corrected T01 values.
- [ ] README includes setup, run instructions, assumptions and limitations, and the requirements and pseudocode are in my own words.
- [ ] `AI_INTERACTION_LOG.md` is complete and honest.
- [ ] Git commits exist and the repository is pushed to GitHub.
- [ ] A fresh clone ran the documented command (Step 25).
- [ ] I answered every checkpoint question in `evidence/checkpoint_answers.md`, in my own words.
- [ ] The recorded walkthrough and the AI history export are uploaded and listed in `evidence/evidence_index.md`.
- [ ] The shared Drive folder contains the source, reports, test evidence and AI log, if the mentor asked for this (handbook Step 28). `[MENTOR TO CONFIRM]`
- [ ] I can explain each module and function without reading AI-generated explanations.
- [ ] I can make a small change and debug a defect without AI.

**Part 2: can I do these with no AI, no internet snippets and no copied answers?** (handbook Step 29). In the live session your mentor will ask you to do these. You may use your own submitted code. Practise each one now, with the AI turned off. In `evidence/self_check.md`, write **Yes** or **Not yet** for each one. Do not write the answers there. **This guide gives no answers.**

- [ ] 1. Explain the path of one CSV row from file loading to the final report.
- [ ] 2. Explain why `csv.DictReader` is used and what type of values it returns.
- [ ] 3. Explain the difference between a list and a dictionary in this project.
- [ ] 4. Explain why validation occurs before calculation.
- [ ] 5. Predict the total revenue if one valid transaction is added: 2 units of a product priced at 30 each.
- [ ] 6. Change the target rule from greater-than-or-equal to strictly greater-than and demonstrate the boundary difference.
- [ ] 7. Fix one defect intentionally introduced by your mentor.
- [ ] 8. Write a small function that returns total revenue for a list of transaction dictionaries.
- [ ] 9. Explain one limitation of the current implementation and propose a practical improvement.

The mentor may also give you a small unfamiliar dataset and ask you to adapt the program without a pre-generated solution.

If an item is "Not yet", go back to your code, your pseudocode and the handbook, and practise it again. Tell the mentor which items are not ready. That is allowed and useful. Hiding it is not.

**Part 3: reflection.** Answer the six end-of-day reflection questions in handbook section 34 in your own words, in `evidence/reflection.md`. Commit and push.

**Final checkpoint.** Do not tell the mentor you are ready until: everything is pushed, `git status` shows nothing to commit, the checklist is filled in honestly, and `evidence/evidence_index.md` lists E1 to E9 with files or links.

**Checkpoint question.** Answer it in your own words in `evidence/checkpoint_answers.md` (write the step number, then your answer), with AI off. Do not move on until you can answer it without looking at this guide:

> Which of the nine items are you least ready for, and what exactly will you practise?

---

## Appendix A. Command quick reference (Windows PowerShell; macOS/Linux changes in brackets)

| Command | What it does | Where it is explained |
|---|---|---|
| `python --version` [`python3 --version`] | Shows the Python version | Step 1 |
| `python -m pip --version` | Shows the pip version | Step 1 |
| `git --version` | Shows the Git version | Step 1 |
| `Get-Location` [`pwd`] | Shows the folder your terminal is in | Steps 3, 7.3 |
| `mkdir data, output, src, tests` [`mkdir data output src tests`] | Creates four folders | Step 3 |
| `git config --global user.name "..."` and `user.email "..."` | Sets your Git identity | Step 4 |
| `git status`, `git remote -v`, `git branch --show-current`, `git pull` | Check the repository state (Option A) | Step 4 |
| `git init`, `git branch -M main`, `git remote add origin <URL>` | Create a new repository (Option B) | Step 4 |
| `git add .`, `git commit -m "..."`, `git push -u origin main`, `git push` | Save and upload work | Steps 4 to 25 |
| `python -m venv .venv` [`python3 -m venv .venv`] | Creates the virtual environment | Step 5 |
| `python -c "import sys; print(sys.executable)"` | Shows which Python runs | Step 5 |
| `.venv\Scripts\python.exe src/main.py` [`.venv/bin/python src/main.py`] | Runs the program without activating the venv | Step 2 |
| `python src/main.py` | Runs the program from the project root | Steps 6, 17 |
| `python src/main.py --target 500` | Passes a target (works only after Step 18) | Steps 18, 21 |
| `python src/data_loader.py`, `python src/data_validator.py` | Run the temporary test blocks | Steps 13, 14 |
| `Get-Content <file>` [`cat <file>`] | Shows a file's contents | Step 12 |
| `Get-ChildItem <folder>` [`ls <folder>`] | Lists a folder | Section 7.3 |
| `echo $LASTEXITCODE` [`echo $?`] | Shows the exit code of the last command | Step 19 |
| `git diff <file>` | Shows what changed in a file | Steps 20, 22 |
| `git restore <file>` | Discards your uncommitted change to that file | Steps 22, 6.3 |
| `git log --format="%h %ad %s" --date=iso` | Shows commits with dates | Step 25 |
| `git clone <URL> day3-fresh-clone-check` | Makes a fresh copy to test | Step 25 |
| `Ctrl+Shift+P` > `Python: Select Interpreter` | Chooses the Python for the project | Step 5 |
| `Ctrl+Shift+P` > `Convert Indentation to Spaces` | Fixes indentation | Section 7.3 |

## Appendix B. What is not in this guide

This guide covers Day 3 only. It does not include the Day 1 and 2 handbook deliverables (`hello.py`, Day 2 exercises A to F, the learning log, the Day 1 notes and the Day 1 and 2 assessment answers). The mentor decides whether those are added. `[MENTOR TO CONFIRM]`
