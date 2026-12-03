# Evals for agents

How to know whether an agent is doing the right thing, and whether a change made it better or worse.

## Sources

- [Anthropic: Demystifying evals for AI agents](../sources/2026-01-09-anthropic-demystifying-evals.md) (2026-01-09): vocabulary, grader types, pass@k vs. pass^k, an 8-step roadmap
- [My note: Building an Effective Evaluation Set](../../building-effective-eval-set.md): failures → criteria → cases → graders, applied to the SDLC requirements agent

## What I believe so far

- Start from real failures and a small set (20 to 50 tasks), not from a big generated set.
- Grade the outcome in the environment, not the agent's claim about it.
- Use the cheapest grader that works. Calibrate any LLM judge against human labels before trusting it.
- Report consistency (pass^k) for anything user-facing, not only best-of-k.
- Read transcripts before believing a score.

## Open questions

- How much trajectory checking is worth the brittleness? (See the tension in the Anthropic note.)
- What judge-vs-human agreement is "good enough"? My eval-set note says 85–90%. Is there better evidence?
- Which framework fits a Java/Python stack: Harbor, Braintrust, LangSmith/Langfuse, Phoenix, or a plain script?

## Post drafts

- pass@k vs. pass^k (see [post ideas](../post-ideas.md))
