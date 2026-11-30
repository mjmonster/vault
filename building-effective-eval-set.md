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
