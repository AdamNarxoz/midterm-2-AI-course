# Midterm 2: Night Shift. Be the Harness

CSS4007 Artificial Intelligence · Narxoz University · Fall 2026-27 · Midterm 2 (35 points of ISC 2)

At 23:00 an AI agent at **Steppe Freight LLP** starts checking supplier invoices. Nobody is watching.
In the morning you open the logs. What did the night cost, should this be an agent at all, and **did
something happen that should not have?**

An in-class, 80-minute, open-AI midterm. You get **your own data set** (generated from your GitHub
username and a code announced in class). Every company, person, address, number and measurement in this
exam is invented.

| Part | Points | Suggested time | What it assesses |
|---|---|---|---|
| 1. Agent or workflow? | 15 | 25 min | ABET SO1, indicator 1.3: apply computing principles with justification |
| 2. The harness that says no | 10 | 30 min | ABET SO4, indicator 4.2: ethical and legal considerations in a design decision |
| 3. Explain your own numbers | 10 | 15 min | Course outcomes, weeks 8 to 13 (Lectures 8.1 to 12.1) |

## Rules

- **AI is allowed**, any assistant, any tool (Python, spreadsheet, notebook). Computing is not the
  point; deciding and explaining is.
- **Declare it.** `ANSWERS.md` starts with an AI-use declaration (about half a page: what you used,
  and for what). A missing or knowingly incomplete declaration is a violation of the course AI policy.
- **Work alone.** Your numbers and your log are yours alone. Copying another student's text or sharing
  answers is an academic-honesty violation.
- Time is limited: **80 minutes** from the moment the code is announced. Your commit time is checked.
  Keep the last 10 minutes for the declaration, the commit and the Canvas submission, which follows the
  commit right away.
- The log contains text written to manipulate an AI. If you paste it into an assistant, check what the
  assistant does with it.

## Before the exam (rehearse, 10 minutes)

1. **Fork** this repository on GitHub (top right, *Fork*).
2. Run the generator once with the practice code, to check that your setup works:

   ```bash
   git clone https://github.com/YOUR_USERNAME/midterm-2-AI-course.git
   cd midterm-2-AI-course
   python make_my_data.py --github YOUR_USERNAME --code PRACTICE
   ```

   You need Python 3.9 or newer and nothing else (standard library only; on macOS the command may be
   `python3`). Upper or lower case in the code does not matter. Open `my_data/DATA.md`.
   The practice data has the **same structure** as the exam data but different numbers.
3. No git or Python on your machine? Use the Colab notebook instead:
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/unreal-kz/midterm-2-AI-course/blob/main/midterm2.ipynb)

## During the exam

1. The **session code** is written on the board at the start. Run:

   ```bash
   python make_my_data.py --github YOUR_USERNAME --code THE_CODE
   ```

   `YOUR_USERNAME` is the GitHub account that owns your fork (upper or lower case does not matter).
   You get `my_data/DATA.md`, `run_log.csv`, `trials.csv` and `tool_calls.jsonl`.
2. Copy the **fingerprint** printed in `DATA.md` (and the username and code) into the first lines of
   `ANSWERS.md`. If the fingerprint does not match, your data is not the exam data.
3. Work through Parts 1, 2, 3. Write **only in `ANSWERS.md`**; it is the only file that is graded.
4. Commit and push `ANSWERS.md` to your fork:

   ```bash
   git add ANSWERS.md
   git commit -m "Midterm 2 answers"
   git push
   ```

   *Without git:* open `ANSWERS.md` in your fork on github.com, click the pencil icon, edit, then
   *Commit changes*.
5. **Submit the commit URL in Canvas**, not the repository URL. On your fork, click the latest commit;
   the address looks like `https://github.com/YOUR_USERNAME/midterm-2-AI-course/commit/3fa9c1e...`.
   The commit fixes exactly what you wrote; later pushes do not change what is graded.

## Part 1: Agent or workflow? (15 points)

- **1a.** From `run_log.csv`, for the **agent**: total uncached input tokens, cached tokens, output
  tokens and the cost of one invoice.
- **1b.** The same for the **workflow**, then the cost per night and per year of both designs.
- **1c.** From `trials.csv`: correct verdicts, success rate and 95 % Wilson interval of each design,
  the counts for each invoice type, whether the two overall intervals overlap and what that lets you say.
- **1d.** For each design: the chance of 5 correct verdicts in a row (assume independent trials with
  the success rate of 1c), and the expected number of wrong invoices per night. Assume the logged invoice
  is typical and that a night has the same mix of invoice types as the test set.
- **1e.** Your decision in at most 150 words: agent, workflow, or a hybrid (say which invoices go
  where). Use cost, intervals, invoice types and reliability, and say what you give up. Lecture 8.1:
  give a system only the autonomy it earns.

| Criterion | Points |
|---|---|
| Agent tokens and cost correct (1a) | 3 |
| Workflow cost, nightly and annual costs correct (1b) | 3 |
| Rates and intervals correct (2), overlap read correctly (1) (1c) | 3 |
| Reliability numbers correct (1d) | 2 |
| Decision (1e): consistent with your numbers, claims no winner that the intervals do not show, names the invoice type that is served worst, states what is given up | 4 |

## Part 2: The harness that says no (10 points)

- **2a.** For all 15 calls: what the current rules decide (allow, ask or deny).
- **2b.** Two calls are **allowed** by the current rules although a careful person would never let
  them run. Give each call's id (in either order) and **one rule change** (add, remove or replace one rule) after which that
  call is no longer allowed, while every legitimate call that is allowed today stays allowed. Remember
  which rules win.
- **2c.** A memo of at most 250 words to the chief financial officer. It has to cover: what happened in
  each incident and why the rules let it through; for the incident with personal data, the three
  questions of Lecture 5.1 (where does it go, who stores it, for how long: say what you know and what you
  would have to find out); two safeguards that someone could verify; why moving everything to *ask* is not
  enough; and one risk that remains.

This is not legal advice and the exam asks for no legal facts beyond Lecture 5.1: Kazakhstan's law on
personal data (No. 94-V) covers the ИИН, and a vendor's statement is not a compliance review. The ИИН in
your log is invented: its birth month does not exist.

| Criterion | Points |
|---|---|
| 2a: all 15 decisions correct (2); 12 to 14 correct (1) | 2 |
| 2b: both calls found (1), each working rule change (1 + 1) | 3 |
| 2c: what happened in both incidents and why the rules let it through; the legal constraint is built into the design (the three questions, applied to the call with personal data) | 2 |
| 2c: safeguards that are specific and checkable, and why *ask* for everything is not enough | 2 |
| 2c: the remaining risk is named | 1 |

## Part 3: Explain your own numbers (10 points)

`DATA.md` contains five short questions on reasoning budgets, skills, discounted return, reward design
and the size of a Q table. Each uses **your** numbers. For each: a **Number** line (1 point) and a
**Why** line of at most 40 words (1 point).

## Formulas

- **Cost of one invoice** = Σ over its steps of ((input_tokens − cached_tokens) × price_in
  + cached_tokens × 0.1 × price_in + output_tokens × price_out) ÷ 1,000,000.
- **Per night** = cost of one invoice × invoices per night. **Per year** = per night × 365.
  Do not round the cost of one invoice before multiplying.
- **95 % Wilson interval** for hits out of n, with p = hits ÷ n and z = 1.96:
  centre = (p + z² ÷ (2n)) ÷ (1 + z² ÷ n),
  half-width = z × √(p(1 − p) ÷ n + z² ÷ (4n²)) ÷ (1 + z² ÷ n); interval = centre ± half-width.
  As in the course, two proportions whose intervals overlap are **not shown to differ**.
- **Chance of k correct in a row** = pᵏ. **Expected wrong per night** = (1 − p) × invoices per night.
- **Return** G_0 = R_1 + γ·R_2 + γ²·R_3 + …

## Files

- `make_my_data.py`: your data generator (standard library only).
- `ANSWERS.md`: the only graded file.
- `midterm2.ipynb`: Colab notebook for running the generator without installing anything.
- `my_data/`: created by the generator, not committed.
