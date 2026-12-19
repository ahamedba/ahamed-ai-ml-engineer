# Week 1 Overview: the redo week

Read this first. It explains how Week 1 works. The four day documents (`Day_01.md` to `Day_04.md`) hold the steps.

Week 1, Day 1 starts on 2026-11-23. The documents say "Day 1" to "Day 5" and give no other dates. The mentor tells you which calendar date each day falls on.

## 1. What Week 1 is

You start again from Day 1 and redo Days 1 to 4 with new training material. Do every step, even where it looks familiar. The aim is that you can build, test and explain each piece yourself.

Day 5 is the first live check, done with AI switched off. Only the mentor decides whether you move on.

## 2. The five-day pattern

| Day | Theme | What you have at the end of the day |
|---|---|---|
| 1 | What AI/ML is. Tools, virtual environment, first script, first commits | Working setup, `hello.py`, notes, first commits, learning log started |
| 2 | Python foundations as small `.py` files. Errors and debugging | Exercise files A to F, committed, with at least three problems logged |
| 3 | Retail sales project: problem and design. AI off for the thinking steps | Requirements, acceptance criteria, data structures, pseudocode and practice files, all in your own words. CSV file and loader |
| 4 | Build and test the retail sales project in `src/` | Project that runs with `python src/main.py`, test table T01 to T11, README, AI log, commits |
| 5 | Live no-AI check, evidence pack, hand-off to the mentor | Check result recorded by the mentor, evidence pack complete |

A normal 4-hour day: about 60 minutes of concepts, 45 minutes of guided example, 90 minutes of independent work, 45 minutes of testing, reflection and evidence. If a step takes much longer, write down the blocker and ask. Do not skip a step silently.

On Day 5 you also get a job-readiness block. The mentor gives its tasks that day. At the end of the week you write a short status update with three headings: done, blocked, next.

## 3. How each step is written

Every step has four parts:

- **Why it matters**: the reason, so you know what the step is for.
- **Do**: the action.
- **Expected**: what you should see. If you see something else, do not change the expected result to match. Find out why.
- **Checkpoint**: a question you answer in your own words in your notes. No answers are given. If you cannot answer it, go back to the step.

## 4. Tools

| Tool | Use |
|---|---|
| Python 3 | Runs your code. Day 1 verifies it. |
| Visual Studio Code with the Python extension | Editor and terminal |
| Git and a GitHub account | History and storage of your work |
| Terminal (the one inside VS Code) | Runs commands |
| Google Drive (synced) | Training material and recordings |

Python references, in this order: the official tutorial https://docs.python.org/3/tutorial/ , the VS Code Python tutorial https://code.visualstudio.com/docs/python/python-tutorial , Git documentation https://git-scm.com/docs , Google ML glossary https://developers.google.com/machine-learning/glossary .

Week 1 needs no Azure resource and no paid service. Azure work starts in a later week with its own guide.

## 5. Where things go

| What | Where |
|---|---|
| Code, tests, `README.md`, test table, learning log, `AI_INTERACTION_LOG.md`, the training CSV files | Your GitHub repository (committed) |
| Screen recordings (code walkthrough, fresh-clone run), exported AI chat history, screenshots | Drive: `02 - Ahamed Submissions\Week_01\`, one subfolder per day: `Day-01`, `Day-02` and so on |
| Training material | Drive: `01 - Training Materials\`. This folder is the mentor's. Read it. Do not delete or rename anything in it. |
| Mentor feedback | Drive: `03 - Mentor Feedback\` |

Use clear file names, for example `day04_walkthrough.mp4` and `day04_ai_chat_export.pdf`.

Suggested layout inside your repository:

```
<your-repo>/
  week-01/
    day-01/            notes/, python/hello.py
    day-02/            exercises/, notes/
    learning-log.md
    AI_INTERACTION_LOG.md      (Days 1 and 2)
    retail-sales-intelligence/ (Days 3 and 4: data/, output/, src/, tests/, docs/, practice/)
```

Treat your GitHub repository as public. Anything you push can be seen by anyone.

## 6. Evidence rules

Evidence shows what you did and that you understand it. Five levels:

1. The work exists (a file, a commit).
2. It ran (terminal output, a recording).
3. You checked the result against an expected value.
4. You can explain it in your own words.
5. You can change it yourself without AI.

Working rules:

- Commit small and often, with a message that says what changed.
- The project must run from a fresh clone using the documented command.
- Keep a learning log: concept, exercise, error, diagnosis, fix.
- Use synthetic data only. No personal data, client data, passwords, keys or tokens in GitHub or Drive.
- Record the test result you actually got. Never write a result you did not see.
- Ask for help after a real attempt, and say what you tried.

## 7. AI rules: you build it, AI helps

You own the design, the code and the result. AI is a helper.

- Try the step yourself first. Then you may ask AI for an explanation, a hint, debugging help or a review.
- Steps marked **[AI OFF]** are done without AI. They are the thinking steps on Day 3.
- Check every AI suggestion. Run it. Do not use code you cannot explain.
- Log each meaningful use in `AI_INTERACTION_LOG.md`: your understanding before, your own attempt, the prompt, what AI said, what you accepted or changed and why, how you tested it, what you can now do without AI. Never write an "independent attempt" after you have seen the answer.
- Export the chat history to Drive (`Week_01\Day-0X\`).
- Never paste personal data, client data, secrets or keys into an AI tool.
- The Day 5 check is done with AI off. Anything you submit must be something you can explain and change without AI.

## 8. The Day 5 live check

The mentor or a coach runs it, with AI off. You may use your own submitted code. Expect to: explain the data flow of your project, predict the output for a changed CSV, and add one validation rule. Other tasks may be added. Each part is recorded as Pass, Partial or Not demonstrated for the four stages Understand, Implement, Defend and Transfer. If a part is not passed, it is repeated with a different variant on the next Day 5. The mentor decides what happens next.

To prepare: on Day 4, practise the three tasks above on your own code.

## 9. Two corrections to the old handbook

You may see the old Day 3 handbook. Two things in it are wrong:

1. **Expected values.** The old handbook says total revenue 1,250.00 and average transaction value 250.00 for the five-row training CSV. The corrected values are **1,270.00** and **254.00**. Check them yourself by hand on Day 3 and again on Day 4.
2. **Line breaks in the summary.** The old report code writes `\\n` (two backslashes). That puts the whole summary on one line with the letters `\n` in it. Use a single `\n`.

If your own hand calculation disagrees with a corrected value, tell the mentor before you continue.

## 10. If you are stuck

Write the exact error, what you tried and what you expected. Then ask the mentor. Do not change expected results, delete evidence or copy a finished solution to move on.
