---
title: "Your next integration endpoint has opinions"
description: "Agents can interpret a request, propose a plan and still get the job wrong. Integration architecture needs to separate useful judgment from permission to act."
pubDatetime: 2026-12-19T09:30:00.000Z
tags:
  - agentic-ai
  - enterprise-architecture
  - integration
heroImage: "/images/endpoint-with-opinions.svg"
heroImageAlt: "An agent proposes a change across a visible boundary; independent checks and an accountable owner control whether execution proceeds."
ogImage: "https://nikolajflojgaard.me/images/endpoint-with-opinions.png"
featured: true
---

An API request fails validation. Annoying, but familiar.

An agent receives the same request, decides the missing information is probably unimportant, and produces a beautifully written plan. That can be more useful. It can also be a more expensive way to be wrong.

The interesting change is not that software suddenly has a personality. It is that we are putting interpretation inside workflows that used to depend on somebody settling the ambiguity before execution.

[Elad Gil's predictions for AI in 2027](https://x.com/eladgil/status/2133665154470683001) make a useful starting point. He argues that adoption will lag capability, that agent teams will become more important, and that organisations will need to redesign how work flows. He also expects agent governance to become a substantial area of activity.

Those are predictions, not a measured tenfold improvement in business productivity. I would not build an architecture around the timetable. The workflow question is worth taking seriously now.

## A valid response can still be a bad decision

Traditional integrations are hardly free of uncertainty. Dependencies time out, events arrive late, and perfectly valid records contain nonsense. We already need reconciliation and operational judgment.

Agents add another source of variability: the system can interpret the goal differently, choose a different route, or fill a gap with an assumption. Its answer may satisfy the response schema while failing the task.

Consider a request to add a delivery-status field to an order interface. An agent identifies a producer, proposes a schema update and lists two consumers. The JSON parses. The field name follows the convention. The explanation is convincing.

But there are three consumers. The third uses a nightly export nobody included in the accessible catalogue.

The agent has not necessarily malfunctioned. It has reached a conclusion from incomplete information. Calling the answer “validated” because it passed a schema check would turn an information gap into an architectural decision.

A useful contract must distinguish **the shape of the answer** from **the basis for accepting it**.

## Give interpretation somewhere safe to happen

The answer is not to remove judgment from agents. That would remove much of their value. Give them room to investigate and propose, while making the boundary between a proposal and an authorised change explicit.

For this example, the agent's job is to prepare a change package containing:

- The requested outcome and any unresolved questions.
- Proposed contract changes, with the current version identified.
- Affected consumers found in specified sources, plus gaps in coverage.
- Supporting references and checks that were actually run.
- A proposed implementation plan, not an assertion that implementation is approved.

“Consumer inventory incomplete” is a useful result. It tells the reviewer where the work stops. “All consumers checked” is dangerous when it really means “all consumers I happened to find.”

The surrounding system should enforce the distinction. A model's confidence is not an access-control decision, and a sentence saying “approved” is not an approval record.

*The diagram above is a proposed design boundary, not a screenshot of a product: interpretation produces a proposal; checks and an accountable owner determine whether it can proceed.*

## One bounded workflow beats an imaginary department

Here is the experiment I would run before hiring a virtual department. It is a hypothetical workflow, not a deployment claim.

Take integration change requests that currently need an impact assessment. Let an agent read approved interface specifications and a versioned consumer catalogue. It can prepare a schema diff, identify likely dependencies and draft a review package. It cannot change a production contract or deploy anything.

Put the result through checks outside the generation step. Does the proposed schema parse? Does a compatibility check flag a breaking change? Do cited specifications exist at the versions named? Were the declared tests actually executed?

Then ask the responsible integration owner to review the package. That person still decides whether the evidence is sufficient, whether an unlisted dependency needs investigation, and whether the proposed behaviour makes business sense.

This is not a claim that human review guarantees correctness. It is a clear allocation of responsibility, with inspectable work to review.

If the first version requires a senior engineer to reconstruct the entire investigation, it has not saved much. A polished document is not the unit of success. An accepted, useful assessment is.

## The handoff needs a receipt

Adding another agent does not remove this boundary. It creates another handoff that needs one.

Suppose a research agent passes its findings to an implementation agent. Which source versions did it inspect? What is still unknown? Is the next agent allowed to open a pull request, or only describe the change? Who owns the result if the two disagree?

Keep one owner for the overall task. Record the scope and outcome of each delegated step. Make “blocked” and “needs clarification” ordinary states, rather than embarrassing exceptions that the system tries to write around.

Otherwise, the architecture has invented a meeting that consumes tokens.

More parallel work can help when tasks are genuinely independent. It can also multiply incompatible assumptions. Add participants because a measured bottleneck warrants it, not because a diagram looks more advanced with twelve boxes.

## Recovery still belongs in the design

Even a narrow workflow has side effects. Opening the same pull request twice is not catastrophic, but it is unnecessary work. Sending duplicate notifications can teach people to ignore the system.

Use stable task identifiers and record whether a requested action actually completed. After a timeout, check the action's status before blindly repeating it. If the underlying specification changes during the assessment, mark the package stale rather than quietly mixing versions.

These are familiar integration problems. Agents do not make them disappear; fluent explanations can make them harder to notice.

This connects to two narrower pieces I have written: [evidence contracts](/posts/2026/2026-10-22-oss-ai-evidence-contracts/) and [agent timeout recovery](/posts/2026/2026-10-22-api-timeout-agent-did-it-twice/). The larger point here is where those controls sit: outside the agent's promise that everything went well.

## Measure the work that survives review

Compare the agent-assisted workflow with the existing process on similar requests. Track elapsed time to an accepted assessment, reviewer effort, missed dependencies and cost per accepted result. Record rework discovered after acceptance too.

A faster first draft is useful only if it does not push a larger bill downstream.

Start with a bounded set of requests and keep the acceptance criteria stable. Expand permissions only when the evidence supports it. If the approach fails, narrow the task or fix the information sources before adding another agent.

The opportunity in Gil's argument is not simply to attach models to every process. It is to redesign the process so useful machine judgment has a place to operate, and a clear point at which it stops being sufficient.

Your next integration endpoint may have opinions. The architecture still needs to decide what those opinions are allowed to change.
