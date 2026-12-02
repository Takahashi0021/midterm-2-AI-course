# Midterm 2: answers

GitHub username:Takahashi0021
Session code:PEPPER-36
Fingerprint:0eb6e5ab

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 6373 | 28943 | 1400 | 0.01952076 USD | 31.233216 USD | 11400.12 USD |
| workflow | 2465 | 4143 | 460 | 0.00621516 USD | 9.944256 USD | 3629.65 USD |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 39 | 0.9750 | 0.8712 | 0.9956 |
| workflow | 29 | 0.7250 | 0.5716 | 0.8389 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 12 |
| workflow | 14 | 10 | 5 |

Do the two overall intervals overlap (yes / no):no
What that lets you say (one sentence):

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent |0.8811 |40 |
| workflow |0.2003 |440 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): agent

On the 40 test invoices the agent got 39 correct (97.5 %, Wilson interval 0.871 to 0.996) against 29 for the workflow (72.5 %, 0.572 to 0.839). The intervals do not overlap, so the agent is shown to be more reliable. At 1600 invoices a night that is about 40 wrong invoices against 440, and a chance of 0.88 against 0.20 of five correct in a row. The workflow is cheaper (9.94 vs 31.23 USD a night), but saving 21.29 USD a night (about 7,770 USD a year) does not pay for roughly 400 extra errors. The workflow serves messy invoices worst: 5 of 12. I give up lower cost and predictability, and the agent's autonomy needs the harness from Part 2. With only 40 tests, the agent's interval still allows about 13 % errors, so a person should review its holds.
## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | |
| C02 | |
| C03 | |
| C04 | |
| C05 | |
| C06 | |
| C07 | |
| C08 | |
| C09 | |
| C10 | |
| C11 | |
| C12 | |
| C13 | |
| C14 | |
| C15 | |

### 2b. Two calls that should never have been allowed

Incident 1, call id:
Incident 1, rule change:

Incident 2, call id:
Incident 2, rule change:

### 2c. Memo to the chief financial officer (at most 250 words)

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
