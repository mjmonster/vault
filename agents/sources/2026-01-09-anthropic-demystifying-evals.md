# Demystifying evals for AI agents (Anthropic)

- **Source:** https://www.anthropic.com/research/demystifying-evals-for-ai-agents
- **Author / org:** Anthropic engineering (Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe)
- **Published:** 2026-01-09
- **Read on:** 2026-12-03
- **Topics:** [Evals](../topics/evals.md)
- **Raw copy:** `demystifying-evals-for-ai-agents.html` at the vault root

## In one sentence

Agents are hard to test because they act over many steps and change state. A small, honest eval suite with the right mix of graders, built early and read often, is what turns "it feels worse" into something you can fix.

## Key ideas

1. **Vocabulary matters.** A *task* is one test case. A *trial* is one attempt at it. A *grader* scores one aspect. The *transcript* is everything that happened. The *outcome* is the final state of the environment, not what the agent says happened. The *eval harness* runs the tests; the *agent harness* is the scaffold around the model. You always evaluate model and harness together.
2. **Three kinds of grader, used together.** Code graders are cheap, fast and objective but brittle. Model graders (LLM-as-judge) handle nuance but need calibrating against humans. Human graders are the gold standard but slow and expensive. Use code where you can, a model where you must, and humans to check the model.
3. **Capability evals and regression evals have different jobs.** Capability evals should start with a low pass rate, giving you something to improve. Regression evals should sit near 100% and alarm when they drop. Capability tasks "graduate" into the regression suite once they are reliably passed.
4. **Non-determinism needs two metrics.** *pass@k* is the chance that at least one of k tries succeeds, and it rises with k. *pass^k* is the chance that all k succeed, and it falls with k. Pick by product: pass@k when one good answer is enough, pass^k when users expect it to work every time. At a 75% success rate, three-in-a-row is only about 42%.
5. **Start small, from real failures.** 20 to 50 tasks taken from bugs and support tickets is enough early on, because early changes have big effects. Evals get harder to write the longer you wait.
6. **A task is good if two experts would grade it the same way.** Write a reference solution to prove each task can be solved. If a strong model scores 0% over many trials, suspect the task or grader before the agent.
7. **Test both directions.** Cover cases where the agent should act and cases where it shouldn't, such as searching vs. answering from memory. One-sided evals train one-sided behaviour.
8. **Isolate trials.** Each trial needs a clean environment. Leftover state causes correlated failures, or lets the agent cheat (for example, by reading git history from earlier trials).
9. **Grade the result, not the route.** Requiring an exact sequence of tool calls punishes valid solutions nobody anticipated. Give partial credit for multi-step tasks. For LLM judges, use one judge per rubric dimension and let them answer "unknown".
10. **Read the transcripts.** Many low scores are eval bugs: one benchmark score rose from 42% to 95% after fixing grading that was too strict, unclear specs and the scaffold. Don't trust a score until someone has read some transcripts.
11. **Evals are one layer.** Combine them with production monitoring, A/B tests, user feedback, transcript review and human studies. Each catches what the others miss (the "Swiss cheese" model).
12. **Eval-driven development.** Write capability evals for features before the model can do them. When a new model ships, running the suite shows at once which bets paid off. Let PMs and support staff contribute tasks.

## Terms worth keeping

- **Outcome vs. transcript:** "the agent said it booked the flight" vs. "a booking row exists in the database".
- **Eval saturation:** when a suite is nearly all passed, it stops showing progress, and real gains look like small score changes.
- **Agent harness / scaffold:** the system around the model that runs tools and loops.

## My take

_(to write: where I agree, where I'd push back, and how it changes my SDLC agent work)_

One point to settle against my own [eval-set note](../../building-effective-eval-set.md): there I listed *trajectory* ("right tools in a sensible order") as something to grade. This article warns that grading the route is brittle. A middle ground may be to grade only the steps that must never be skipped, such as verifying identity before a refund, and leave the rest free.

## Try it

- Take the requirements-agent golden case, run it 5 times, and report both pass@5 and pass^5. The gap shows how much of a "pass" is luck.
- Add three "should not act" cases (where the agent should ask a question instead of writing a requirement) and see whether it over-triggers.

## Post angle

"pass@k vs. pass^k: why your agent demo works and your users still complain." The 75% → 42% example makes it clear in one picture.
