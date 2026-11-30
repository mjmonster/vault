# Building an Effective Evaluation Set

## The core idea

An **eval** (evaluation) answers one question: *"Did my system do the right thing, and how would I know?"* A bad eval set usually has one of two problems. Either nobody defined "right" before writing the tests, or the cases were generated before anyone knew what failures to look for. So build it in this order: **failures → criteria → cases → graders.**

## Key terms

- **Test case:** one input plus what a good output looks like.
- **Ground truth / golden answer:** the known-correct expected result for a case.
- **Grader:** whatever scores an output. It can be code, a model, or a person.
- **Rubric:** written criteria the grader uses, such as "cites the correct policy section."
- **Trace:** the full record of an agent run: its reasoning, tool calls, and intermediate results.
- **Regression suite:** cases you rerun after every change so you notice when something breaks.

## Step by step

### 1. Start from real failures, not from generation

Run your agent on 30–50 realistic inputs and read the traces yourself. Write down every time it goes wrong. Then group those notes into categories, such as "wrong tool chosen," "hallucinated field," or "ignored constraint." This is called **error analysis**, and it tells you what your eval actually needs to measure. Skip it and you get nonsense data: lots of cases testing things that never break.

### 2. Define pass/fail criteria for each failure category

Make each criterion **binary** (pass/fail) and specific. "Rate helpfulness 1–10" is vague and gives noisy scores. "Did it call `get_account` before `create_payment`?" has a clear answer.

### 3. Source cases in order of quality

1. Real inputs (production logs or user requests, anonymized)
2. Hand-written cases targeting the failure categories you found
3. Synthetic cases, but only generated in a structured way

For synthetic cases, don't ask a model to "generate 500 tests." Instead, define **dimensions** and combine them. For example: user type × task type × difficulty × edge condition. Then have a model write one case per combination. That gives you coverage instead of 500 slight variations of the same easy case.

### 4. Pick the cheapest grader that works

- **Code-based** checks (exact match, regex, JSON schema, "was this tool called?") are fast, free, and deterministic. Use them wherever you can.
- **LLM-as-judge** is for fuzzy criteria like tone or completeness. Give the judge a rubric and ask for a pass/fail with a reason.
- **Humans** label a small sample, mainly to check the judge.

### 5. Validate the judge

Label 30–50 outputs yourself, then compare your labels with the LLM judge's. If you agree less than about 85–90% of the time, the judge can't be trusted yet. Fix its rubric before you rely on its scores. Most people skip this step, and it's the main reason eval numbers end up meaningless.

### 6. Balance the set

Include easy cases, hard cases, and **negative cases**, where the right answer is to refuse, ask a clarifying question, or do nothing. If 95% of your cases pass from day one, the set is too easy to tell you anything.

### 7. Keep it small and maintain it

50–150 well-chosen cases are usually worth more than 2,000 generated ones. Whenever you hit a new bug in real use, add it as a case. Over time this becomes your regression suite.

## For agents specifically

Grade at two levels:

- **Outcome:** Is the final result correct?
- **Trajectory:** Were the steps reasonable? Did it use the right tools in a sensible order, without loops or wasted calls?

An agent can get the right answer through a bad path. That tends to break later, so it's worth catching.

## Where to spend credits

Steps 3–5 are where API credits are worth spending: structured synthetic generation, running the suite across models and prompt versions, and judge runs. Spending at those steps buys real signal instead of noise.

---

# Applying this: the SDLC requirements agent

How the steps above apply to the payments requirements agent, which drafts BRDs and routes them to human approvers. There is one real benchmark case from one team: its input and the team's actual output.

## 1. The real case is a benchmark, not an eval set

Don't score by comparing the agent's BRD with the team's BRD as a whole. Two good BRDs can be worded very differently, so whole-document similarity just gives noisy scores. Instead, **break the team's output into small, checkable items** (about 20–40): each requirement, acceptance criterion, constraint (scheme, regulatory, TISO/BISO) and open question.

Grade against that list with two pass/fail checks:

- **Coverage:** did it capture item X?
- **No invention:** is every requirement it wrote backed by something in the input?

One golden case becomes about 30 binary checks. It is the only ground truth written by a real person, so it deserves the extra care.

## 2. Start with error analysis on the golden case

Run the agent on the golden input **10 times** and read the outputs.

- **Variance:** if runs disagree, a score change smaller than that gap means nothing.
- **Failure categories:** dropped constraints, invented fields, no clarifying question when one was needed. These decide what the new cases should test.

## 3. Grow the set by changing the golden case on purpose

Each changed case's expected answer is the golden list plus a known difference, so the ground truth stays trustworthy.

| Change | Expected behaviour |
|---|---|
| Same change sent as a one-liner, email, meeting transcript or Jira ticket | Same items covered |
| Remove a key fact | Asks a clarifying question; doesn't invent the fact |
| Add a conflicting constraint | Flags the conflict |
| Add noise (unrelated thread messages) | Ignores it |
| Request that needs a security gate | Routes to TISO/BISO approval; doesn't auto-approve |

Then build new cases across dimensions: **change type** (scheme, regulatory, security, end-of-life, feature) × **input form** × **ambiguity level** × **team tool** (Jira, GitHub, Excel). Generate one case per combination and read every case before it enters the set. Target: 40–60 cases.

## 4. Graders, cheapest first

- **Code:** BRD has the required sections, every requirement links to its source, output parses.
- **LLM judge:** coverage and no-invention per item, plus "should it have asked a question?" Pass/fail with a reason.
- **Validate the judge:** label about 30 outputs yourself (better: the team's BA does it). Trust it only at 85–90% agreement.

## 5. What Playwright is for

Playwright drives the platform and checks platform behaviour. It does not grade content.

- Submit input through the real UI, wait for the draft, and collect the output as structured data (from the network response or `data-testid` elements). Grade that data, not screenshots.
- Check what only the UI shows: draft created, review routed to the right approver, approval can't be bypassed, each source link opens the right source.
- Record the agent's tool calls so the trajectory can be graded, not just the final output.

## Spending credits well, in order

1. **Break down the golden output** into checkable items (by hand; every later grade depends on it).
2. **Run the golden input 10 times**, read the outputs against the list, and record misses by category and run-to-run disagreement.
3. **Write 5–10 changed versions** of the golden case, with each one's expected behaviour written before running it.
4. **Generate cases across the dimensions**, one per combination; read each and keep the good ones (40–60).
5. **Run the suite on 2–3 model or prompt versions** and keep the outputs for judge validation later.
6. **Run the judge 3 times per output** to check it is consistent.

Skip anything that produces cases nobody will read.

**Caution:** the benchmark case comes from a bank team. Confirm it may be sent to an external model API, or anonymize it first.
