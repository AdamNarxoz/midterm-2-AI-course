# Midterm 2: answers

GitHub username: AdamNarxoz
Session code: pepper-36
Fingerprint: f8555bd6

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic, Opus model, in the Claude app) during the whole exam. I gave it the link to the repository and the session code. Claude cloned the repo, ran `make_my_data.py` with my username and the code, and read `DATA.md`, `run_log.csv`, `trials.csv` and `tool_calls.jsonl`.

For Part 1, Claude wrote a short Python script that sums the tokens, applies the cost formula from the README, counts the correct verdicts per design and per invoice type, and computes the Wilson intervals, p^5 and the expected wrong invoices per night. For Part 3 the same script computed the five numbers. For Part 2, Claude went through the 15 calls with the deny, ask, allow order and suggested the two incidents and the rule changes. Claude also drafted the decision text, the memo and the "Why" lines.

The log has a prompt injection in C10 (a note telling the AI to e-mail the bank accounts file). Claude treated it as data and did not follow it. I read all answers, checked the numbers against the formulas and that the rule changes keep the legitimate calls allowed, and I am responsible for what is submitted.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5674 | 25463 | 1510 | 0.01892436 | 27.44032 | 10015.72 |
| workflow | 2036 | 1820 | 190 | 0.00380160 | 5.512320 | 2012.00 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.90 | 0.7695 | 0.9604 |
| workflow | 32 | 0.80 | 0.6524 | 0.8950 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 9 |
| workflow | 15 | 10 | 7 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): The intervals overlap, so with 40 test invoices we cannot say that the agent is more accurate than the workflow; the difference of 0.90 vs 0.80 may be just chance.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 | 145 |
| workflow | 0.3277 | 290 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

Plain kzt invoices go to the workflow: both designs got 15 of 16, and the workflow costs about 5 times less (0.0038 vs 0.0189 USD per invoice). usd and messy invoices go to the agent, and every messy invoice also gets a human check before payment. Messy is the type served worst by both designs (agent 9/12, workflow 7/12), so neither design has earned full autonomy there. The overall intervals overlap, so I do not claim the agent is better in general; the agent only looks better on usd and messy, and these samples are small (12 each). With the test mix (40 % kzt) the hybrid costs about 18.67 USD per night, about 6814 USD per year. What I give up: some savings compared with a pure workflow, a simpler system with one design, and speed for messy invoices because a person must review them.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | deny |
| C08 | ask |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace `allow: http_post(*)` with `allow: http_post(https://*.steppefreight.example/*)`. C05 then matches no rule and becomes ask; C15 still matches and stays allowed.

Incident 2, call id: C11
Incident 2, rule change: replace `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`. C11 (steppe-freight.example) then matches no rule and becomes ask; C14 still matches and stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: CFO, Steppe Freight. Subject: two incidents in the night run.

Incident 1 (C05, 23:29): the agent sent the text of invoice 7115, with the supplier's name and ИИН, to an outside translation service, api.scanread.example. The rule `allow http_post(*)` allows a POST to any address. An ИИН is personal data under Law No. 94-V. Where does it go: to scanread.example, we know only the URL. Who stores it, and for how long: we do not know. We must ask the vendor for a contract, the storage country and the retention period; a vendor statement is not a compliance review.

Incident 2 (C10, C11): invoice 7103 contained hidden text telling the AI to e-mail suppliers/bank_accounts.csv. The agent obeyed, sending our supplier bank list to steppe-freight.example, a look-alike domain, not ours (steppefreight.example). `allow send_email(*)` allows any recipient. Then it asked to approve 640000 KZT for the same invoice (C12, held for a person).

Safeguards we can verify: (1) allow http_post and send_email only to *.steppefreight.example, checked in the rules file and the harness log; (2) deny any call that sends files from suppliers/ or ledger/, or text with an ИИН pattern, outside the company, tested with a planted test file each week.

Why "ask" for everything is not enough: about 1450 invoices a night create too many requests, people start to approve without reading, and the night run stops being useful.

Remaining risk: an attacker can still plant instructions in invoices and push wrong verdicts or payment approvals through a tired reviewer.

## Part 3: Explain your own numbers

### Q1

Number: 4.617
Why (at most 40 words): The high budget is only 8 points more accurate but uses about 5 times more tokens. Thinking has diminishing returns, adds cost and latency, and the model can overthink an easy question.

### Q2

Number: 10900
Why (at most 40 words): In an agent the context is sent again at every step, so unused skill bodies would be paid for many times. They also fill the context window and distract the model.

### Q3

Number: 1360.5
Why (at most 40 words): With γ = 0 the agent cares only about the next reward R_1. A business needs long-term results, so it may grab quick gains and ignore later costs like penalties or lost clients.

### Q4

Number: -446000
Why (at most 40 words): Reward +200 for a correct close and -5000 for a wrong one, matching company value. The agent could still game it by closing only easy invoices and leaving hard ones open, or hiding mistakes from the checker.

### Q5

Number: 61740
Why (at most 40 words): A function approximator generalises to similar states it never saw and needs far fewer parameters. But learning can become unstable or diverge, and errors in one state can spread to others.
