# Day 3 Start Here (one page)

**For:** Ahamed Basha J. **Status:** DRAFT for the mentor's review. The full guide is `vscode-day3-student-guide.md`. Follow the full guide step by step. This page is the map.

## What you are doing
Build the Day 3 Retail Sales Intelligence program as a normal Python project in **Visual Studio Code**, not in a browser notebook. Use `git` from the first minute. Collect the evidence while you work, not at the end.

**The live session with your mentor, without AI, is what proves your learning.** Your files, commits and recordings show how you worked. They do not prove who wrote the code.

## Two mistakes in the handbook (the program is right, the handbook text is wrong)
1. For the 5-row training CSV, correct total revenue is **1,270.00** and average is **254.00**. The handbook says 1,250.00 and 250.00. Use the correct values, including in test T01.
2. Handbook Step 18 shows `\\n` at the end of each summary line. Use a single `\n`, or the whole summary lands on one line.

## The path (each step in the full guide has: why it matters, the action, the expected result, a checkpoint and a checkpoint question)
| Part | Steps | You will |
|---|---|---|
| 1 Tools | 1 to 2 | Check `python --version`, `git --version`, VS Code with the Microsoft Python extension, a GitHub account. Know the PowerShell script-policy problem. Do not change security settings yourself |
| 2 Project | 3 to 6 | Open `day-03-retail-sales-intelligence` in VS Code (the folder itself). Make `data/ output/ src/ tests/`. First commit. Create `.venv`, select the interpreter. Run `python src/main.py` **from the project root** |
| 3 Think | 7 to 11 | Write requirements, acceptance criteria and pseudocode **in your own words**. Do the four practice exercises. AI off |
| 4 Build | 12 to 19 | CSV, `data_loader.py`, `data_validator.py`, `sales_calculator.py`, `report_generator.py`, `main.py`. Then `--target` and missing-file handling yourself, AI off |
| 5 Test and submit | 20 to 26 | Test dataset, `tests/test_cases.md` (T01 to T11, one value calculated by hand), README, AI log, push, **fresh clone and run**, 5 to 10 minute walkthrough of one CSV row |
| 6 AI | Part 6 | Attempt first, then ask for hints and explanations. No finished solutions. AI off in the steps marked **[AI OFF]** |
| 7 When it fails | Part 7 | Read the traceback from the bottom. Debug sequence. `ModuleNotFoundError`, `FileNotFoundError`, `IndentationError`, `NameError` |
| 8 Ready | 27 to 28 | Export AI history. Checklist. Self-check for the live no-AI session. Reflection |

## Run location matters
Always run from the project root: `python src/main.py`. If you run from another folder, the program cannot find `data/sales_transactions.csv` (`FileNotFoundError`). A `ModuleNotFoundError` is a different problem. It means the `.py` file is missing, misspelled or not saved.

## Commits
Small, often, with a meaningful message. Before any AI-assisted change: commit `before AI: ...`. After it: commit `AI-assisted: ...`. Read the change in the Source Control panel (`Ctrl+Shift+G`).

## Evidence you submit
| ID | What |
|---|---|
| E1 | Small dated commits, pushed to GitHub, with before and after commits for AI changes |
| E2 | Terminal output or a short recording of the program running, including a fresh `git clone` into a new folder and the documented run command |
| E3 | `tests/test_cases.md`: expected and actual for T01 to T11, with one hand-calculated value |
| E4 | `README.md`, with requirements and pseudocode in your own words |
| E5 | `AI_INTERACTION_LOG.md` in the handbook format, with your own attempt written before any AI use |
| E6 | Exported AI chat or agent history for the day (method **TO BE CONFIRMED**) |
| E7 | A 5 to 10 minute recorded walkthrough following one CSV row through your code |
| E8 | `evidence/self_check.md`: ready for the live no-AI session (nine items, answers not included) |
| E9 | `evidence/checkpoint_answers.md`: your own-words answers to each checkpoint question |

## Stuck?
Write down the exact error text, the command, the folder your terminal is in, and what you tried. Send it to your mentor. Do not skip a step in silence.

**Boxes the mentor fills in first:** project location (inside your existing repo, or a new repo), what happens to your notebooks, your AI tool and how to export its history, your operating system (Windows assumed), and where to upload recordings.
