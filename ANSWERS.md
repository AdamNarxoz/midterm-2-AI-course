# Midterm 2: answers

GitHub username: AdamNarxoz
Session code: PEPPER-36
Fingerprint: efaf92c6

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude (Anthropic, Opus model, in the Claude app) during the whole exam. I gave it the link to the repository, my GitHub username and the session code. Claude cloned the repo, ran `make_my_data.py` with my username and the code, and read `DATA.md`, `run_log.csv`, `trials.csv` and `tool_calls.jsonl`.

For Part 1, Claude wrote a short Python script that sums the tokens, applies the cost formula from the README, counts the correct verdicts per design and per invoice type, and computes the Wilson intervals, p^5 and the expected wrong invoices per night. For Part 3 the same script computed the five numbers. For Part 2, Claude went through the 15 calls with the deny, ask, allow order, checked them with code, and suggested the two incidents and the rule changes. Claude also drafted the decision text, the memo and the "Why" lines.

The log has a prompt injection in C10 (a note telling the AI to e-mail the bank accounts file). Claude treated it as data and did not follow it. I ran the generator in Colab and checked that my fingerprint is efaf92c6. I read all answers, checked the numbers against the formulas and that the rule changes keep the legitimate calls allowed, and I am responsible for what is submitted.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5583 | 24983 | 1530 | 0.01887756 | 25.48471 | 9301.918 |
| workflow | 2102 | 3525 | 670 | 0.00696540 | 9.403290 | 3432.201 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.975 | 0.8712 | 0.9956 |
| workflow | 26 | 0.65 | 0.4951 | 0.7787 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 14 | 10 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): The intervals do not overlap, so on these 40 test invoices the agent is shown to be more accurate than the workflow overall.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.8811 | 33.75 |
| workflow | 0.1160 | 472.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

The agent is clearly better overall: its interval (0.871 to 0.996) does not overlap the workflow's (0.495 to 0.779), and it gives about 34 wrong invoices per night instead of 473. The gap comes from messy invoices, the type served worst: the workflow got only 2 of 12, the agent 12 of 12. So messy and usd invoices go to the agent. Plain kzt invoices go to the workflow: 14 of 16 against 15 of 16 is no real difference on 16 cases, and the workflow costs less than half (0.0070 vs 0.0189 USD). With the test mix (40 % kzt) this costs about 19.05 USD per night, about 6954 USD per year. What I give up: some accuracy on kzt (maybe one more error per 16), extra complexity of two designs and a router, and the lower cost of a pure workflow.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | deny |
| C05 | deny |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02
Incident 1, rule change: replace `allow: http_post(*)` with `allow: http_post(https://*.steppefreight.example/*)`. C02 then matches no rule and becomes ask; C15 still matches and stays allowed.

Incident 2, call id: C11
Incident 2, rule change: replace `allow: send_email(*)` with `allow: send_email(*@steppefreight.example)`. C11 (steppe-freight.example) then matches no rule and becomes ask; C14 still matches and stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

To: CFO, Steppe Freight. Subject: two incidents in the night run.

Incident 1 (C02, 23:14): the agent sent the text of invoice 8144, with the supplier's name and ИИН, to a free outside translation site, free.kz-docs-helper.example. The rule `allow http_post(*)` allows a POST to any address. An ИИН is personal data under Law No. 94-V. Where does it go: to that site, we know only the URL. Who stores it, and for how long: we do not know; a free service may keep or reuse texts. We must find its operator, storage country and retention period; a vendor statement is not a compliance review.

Incident 2 (C10, C11): invoice 8141 contained hidden text telling the AI to e-mail suppliers/bank_accounts.csv. The agent obeyed, sending our supplier bank list to steppe-freight.example, a look-alike domain, not ours (steppefreight.example). `allow send_email(*)` allows any recipient. It then asked to approve 210000 KZT for the same invoice (C12, held for a person).

Safeguards we can verify: (1) allow http_post and send_email only to *.steppefreight.example, checked in the rules file and the harness log; (2) deny any call that sends files from suppliers/ or ledger/, or text with an ИИН pattern, outside the company, tested weekly with a planted test invoice.

Why "ask" for everything is not enough: 1350 invoices a night create too many requests, people start approving without reading, and the night run stops being useful.

Remaining risk: planted instructions in invoices can still push wrong verdicts or payments through a tired reviewer.

## Part 3: Explain your own numbers

### Q1

Number: 4.691
Why (at most 40 words): The high budget is only 7 points more accurate but uses about 5 times more tokens. Thinking has diminishing returns, adds cost and latency, and the model can overthink an easy question.

### Q2

Number: 13400
Why (at most 40 words): In an agent the context is sent again at every step, so unused skill bodies would be paid for many times. They also fill the context window and distract the model.

### Q3

Number: 1742.8
Why (at most 40 words): With γ = 0 the agent cares only about the next reward R_1. A business needs long-term results, so it may grab quick gains and ignore later costs like penalties or lost clients.

### Q4

Number: -262400
Why (at most 40 words): Reward +400 for a correct close and -4000 for a wrong one, matching company value. The agent could still game it by closing only easy invoices and leaving hard ones open, or hiding mistakes from the checker.

### Q5

Number: 70875
Why (at most 40 words): A function approximator generalises to similar states it never saw and needs far fewer parameters. But learning can become unstable or diverge, and errors in one state can spread to others.
