# December 2026 model routing update

The bundled schema-v4 policy prefers GPT-6.3 Astra for demanding stages,
GPT-6.2 Sol for everyday engineering, and GPT-6.1 Terra for bounded visual
reasoning, screen work, and natural writing. These exact IDs appeared in the
Codex desktop worker catalog queried on 2026-12-14. All three listed `low`,
`medium`, `high`, `xhigh`, and `max`. GPT-6.3 Astra also listed `persistent`.
The listing establishes visibility in that session. Each dispatch needs
evidence from the runtime that will execute it, including any required input
modality or tool. [Codex model guide](https://developers.openai.com/codex/models),
[GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol),
[GPT-6.1 Terra](https://developers.openai.com/api/docs/models/gpt-6.1-terra).

## What changes with Astra

- **Hard multi-step work.** GPT-6.3 Astra can follow project conventions, check
  its work, and revise its approach when a check fails. Keep tightly coupled
  diagnosis, implementation, and self-check in the same hard stage when they
  share evidence and ownership. Give the worker acceptance criteria and an
  observable way to check them. Retain independent review when required.
  [GPT-6.3 Astra model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra).
- **Source media.** Astra can reason over original audio, including tone and
  background sound. The Responses API video tool can inspect a recording
  across timestamps. Both can change which worker is eligible. A Codex
  catalog entry alone establishes neither the audio input path nor the video
  tool. The source-media example guides worker selection for substantive
  acoustic or temporal judgment. Verify runtime capabilities and check each
  criterion against the source evidence it requires. A controller can extract
  fixed-rubric evidence at named timestamps directly when it verifies access to
  the required media and tools and meets every direct criterion.
  [GPT-6.3 migration guide](https://developers.openai.com/api/docs/guides/latest-model).
- **Persistent mode.** Codex desktop documents this mode for sustained,
  multi-stage iteration and waiting for new input. The router's worker
  contract continues to select fixed reasoning efforts. When the user
  chooses Persistent, use the Codex session control and state the desired
  outcome, checks, and stopping condition.
  [Codex long-running work](https://learn.chatgpt.com/docs/long-running-work).

## Workspace adoption

New workspaces receive the updated bundled config on initialization. For an
existing workspace, compare `.codex-model-router/routing.json` with the new
template. If it is a stock copy, replace it with the updated template. For a
customized file, merge the relevant `runtime_resolution`, source URLs, and
Astra source-media example into the local policy and preserve local execution rules. To
adopt Terra as a distinct role in a customized schema-v3 workspace, follow
the [schema-v4 adoption steps](terra-support.md#workspace-adoption) first.

Install the updated plugin from the local marketplace and open a new Codex
task to load its guidance. Select the controller model in Codex separately.

## Evaluation

The dispatch and routing tests use synthetic catalogs. Historical runs
retain their original model and pricing pins. For an exact-model comparison,
use current model-specific price cards, including long-context thresholds,
and the matched performance protocol. The new routing defaults are based on
documented capabilities and runtime visibility. Quality, end-to-end latency,
and total cost for these selectors require matched live evaluations.
[API pricing](https://developers.openai.com/api/docs/pricing) ·
[Matched performance protocol](../../../evals/PERFORMANCE_PROTOCOL.md)
