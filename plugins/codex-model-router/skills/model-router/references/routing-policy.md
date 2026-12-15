# Worker model selection

Use this reference only when selecting or escalating a delegated worker.
Ownership and topology come from the decision resolver; packet/collection
rules are in [delegation.md](delegation.md).

The validated workspace config is canonical for examples, efforts, and local
rationales. Read it when its injected digest changes or it is unavailable in
context. Model classes are preferences, not runtime identifiers or proof of
availability. Verify the exact model, effort, modalities, and tools against the
current runtime before dispatch.

| Task profile | Preferred role | Starting effort |
| --- | --- | --- |
| Clear repeatable work, fixed-format summaries | GPT-6 Luna | Low, then Medium if needed |
| Bounded visual comparison, precise screen work, natural writing (schema v4) | GPT-6.1 Terra | Medium |
| Everyday coding, repository discovery, technical writing, triage, routine review | GPT-6.2 Sol | Medium; High for difficult cases |
| Complex implementation, integration, open-ended analysis | GPT-6.2 Sol | High; Xhigh if needed |
| Open architecture/security decisions, conflicting research evidence, complex design or multi-app recovery | GPT-6.3 Astra | High; Xhigh for demanding work |
| Substantive acoustic or temporal judgment in a recording | GPT-6.3 Astra with verified audio input or a video inspection tool | High; Xhigh for demanding work |

Route each packet by the work still requiring judgment, not its filename or
the parent task's topic. Rendering supplied values or an already approved
decision is focused implementation, not making that decision. A separate
review of fixed facts may use a routine verification model unless the actual
requested review needs deeper judgment. Keep the whole-request permissions
and independent-review requirement; do not upscale every stage merely because
one stage is demanding. Router meta-task review applies to actual router or
benchmark assessment/change, not incidental terms in paths or input data.
The mandatory highest-suitable-model review for actual router meta-tasks below
still applies; a cheap implementation packet does not remove that obligation.

Use the least expensive available model and lowest supported effort that can
meet the acceptance criteria. Reserve Astra/xhigh for demanding hard kernels;
max is exceptional after xhigh is inadequate. The plugin selects only low,
medium, high, xhigh, and max, subject to runtime support. Escalate for ambiguity,
risk, or failed verification. No capable available worker means a blocker.

Try the configured compatibility fallback order when a preferred selector is
unavailable. The bundled order is:

- Astra: `gpt-6.3-astra`, `gpt-6.2-astra`, `gpt-6-astra`.
- Sol: `gpt-6.2-sol`, `gpt-6.1-sol`, `gpt-6-sol`.
- Terra: `gpt-6.1-terra`.
- Luna: `gpt-6-luna`.

Skip any selector missing the requested effort, modality, or tool. If the role
has no eligible selector, choose another verified capable model or report the
missing capability.

## GPT-6.3 Astra

Give the worker one coherent hard stage, including the relevant sources,
constraints, write scope, acceptance criteria, and checks it can run. Within
that stage, let it choose and revise its approach when a check fails. Keep
routine preparation and independent verification in their own stages when
they have distinct ownership. Use Terra for bounded image or screen judgments
and Sol for ordinary coding, even when they feed an Astra stage.

The [model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
documents native audio and a video inspection tool in the Responses API.
Confirm the current Codex surface can supply source audio or expose a video
inspection tool before routing work that requires it. A transcript or still
frame can support only the criteria it actually covers. Flag any criterion
that still needs source media.

The `astra-source-media` example uses `evaluate` so the resolver determines
ownership. A controller can extract fixed-rubric evidence at named timestamps
after verifying access to the required media and tools and satisfying every
bounded direct criterion. Delegate substantive acoustic or temporal investigation.

[Persistent mode](https://learn.chatgpt.com/docs/long-running-work) lets a
Codex session keep iterating across stages toward a defined goal. Use the
session control when the user chooses that workflow. Record an outcome,
verification criteria, and a stopping condition. Worker routing uses fixed
efforts even when the session catalog advertises `persistent`.

Schema-v3 Terra examples keep their legacy in-memory mapping to Sol; apply the
Terra role and fallback only to schema v4. Do not rewrite local customizations.
With no matching example, use the capability-based roles above; v3 retains the
Luna/Sol/Astra fallback. High-stakes or ambiguous visual judgments and demanding
multi-application workflows warrant Astra. Fixed-format writing remains Luna
work; technical writing with repository judgment remains Sol work.

For router self-improvement, routing-policy review, evaluation design, and
benchmark selection, select an independent reviewer separate from the
implementer, using the highest suitable available model. This review signal
sets INDEPENDENT_REVIEW and applies to follow-ups as well.

The [model update note](../../../docs/model-update-2026-12.md) records current
sources and runtime observations. Verify current exact-model prices
before estimating evaluation cost; API rates do not establish Codex billing.
For performance claims, use the repository's [matched performance protocol](../../../../../evals/PERFORMANCE_PROTOCOL.md),
including quality parity, all-session cost, and repeated interleaved runs with
one end-to-end timing boundary. Synthetic spans and call counts do not prove
speed or savings.
