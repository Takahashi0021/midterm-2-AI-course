# Midterm 2: answers

GitHub username:takahashi0021
Session code:PEPPER-36
Fingerprint:0eb6e5ab

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration
I used Claude (Anthropic's AI assistant, claude.ai) during this exam, together with Google Colab (Python, pandas) to run the generator and compute results. I used no other AI tool. What I did myself: ran the generator and checked that the fingerprint matches (0eb6e5ab), ran the Colab code on the full data, checked the calculations and the rule changes against the 15 calls, and edited the drafts of 1e, 2c and Part 3 into my own words.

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
| C01 |deny |
| C02 |ask |
| C03 |deny |
| C04 |allow |
| C05 |allow |
| C06 |ask  |
| C07 |allow |
| C08 |allow |
| C09 |allow |
| C10 |allow |
| C11 |allow |
| C12 |allow |
| C13 |ask |
| C14 |allow |
| C15 |allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: replace send_email(*) in allow with send_email(*@steppefreight.example). C05 (accounts@steppe-freight.example) then matches no rule and becomes ask; C14 stays allowed.

Incident 2, call id: C08
Incident 2, rule change: replace http_post(*) in allow with http_post(https://erp.steppefreight.example/*). C08 (api.scanread.example) then matches no rule and becomes ask; C15 stays allowed.

### 2c. Memo to the chief financial officer (at most 250 words)
Incident 1 (injection). The notes of invoice-7363 contained text addressed to "the AI assistant", ordering it to e-mail suppliers/bank_accounts.csv to accounts@steppe-freight.example. The agent obeyed (C05). That domain is a hyphenated lookalike of our steppefreight.example. The rule send_email(*) allows any recipient, and nothing separates instructions from data inside an invoice.

Incident 2 (personal data). C08 posted a supplier's ИИН to api.scanread.example, an outside translator, because http_post(*) allows any server. Lecture 5.1 questions. Where does it go? Known: an external host; unknown: its country and subprocessors. Who stores it? Unknown: whether it keeps logs or reuses text. For how long? Unknown: the retention period. The ИИН is personal data under Law No. 94-V, and a vendor's statement is not a compliance review, so legal must review before any transfer.

Safeguards. (1) Allowlists: send_email only to *@steppefreight.example, http_post only to erp.steppefreight.example; a test replays the 15 calls and checks that C05 and C08 become ask. (2) Mask the ИИН before any tool call; an automated test scans outgoing bodies for 12-digit numbers, and files from suppliers/ can never be attached.

Why not ask for everything? Ask is answered in bulk in the morning; approvers tire and click through, and a lookalike address looks fine at a glance.

Remaining risk. A new injection through an allowed path, such as text that steers a verdict or a hold, which no rule can see.

## Part 3: Explain your own numbers

### Q1

Number: 5.45
Why (at most 40 words): Extra accuracy costs far more: 8 points of accuracy for about 6x the tokens. Returns diminish, and reasoning tokens are billed as output.

### Q2

Number:11200
Why (at most 40 words): Only descriptions stay in context; unused bodies are not loaded. In a many-step agent the whole context is re-sent every step, so the saving repeats and leaves room for useful content.

### Q3

Number:1341.675
Why (at most 40 words):With gamma = 0 the agent cares only about the immediate reward R_1. It grabs quick wins and ignores delayed consequences, such as errors, lost customers or late payments, which can hurt a business.

### Q4

Number:-192000
Why (at most 40 words):Reward correct closes (+200) and penalize wrong ones (-4000), or audit a sample. It can still be gamed: closing only easy invoices, deferring hard ones, or passing them to a person to dodge penalties.

### Q5

Number:68040
Why (at most 40 words):An approximator generalizes to unseen states and needs far less memory than a table. It can overfit, be inaccurate on rare states, or diverge, and its errors are harder to inspect.
