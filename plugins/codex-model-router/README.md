# Codex Model Router

Codex Model Router is a local Codex plugin that instructs the primary agent to
decide execution ownership before its first business action. Qualifying local,
bounded work may run directly. Nontrivial work is delegated, and only then does
the router select a suitable worker model and reasoning effort. The plugin
injects policy; it does not spawn agents itself.

## Controller/Worker Contract

Before inspecting business files, researching, running commands, editing,
testing, invoking a task Skill, or making a network call, the controller records
a validated routing decision contract and emits
`ROUTE: DIRECT — <rule/reason>` or
`ROUTE: DELEGATE — <topology/rule/model/effort/reason>`. Skills define HOW, not WHO.

For a mixed DELEGATE request, the controller records a stage DAG with stable
IDs, owners, dependencies, exclusive write scopes, context budgets, acceptance
criteria, and self-checks. It may execute an easy, low-context stage only after
a separate decision for that stage resolves DIRECT. The hard kernel goes to the
lowest capable worker, with Astra/xhigh reserved for demanding work and max
for exceptional cases. A cheap worker can handle an easy stage when its tool
output would burden controller context. The controller does not repeat a
worker-owned stage; whole-request permissions and review still apply.

DIRECT requires one local scope, one bounded known outcome, and no network or
synchronization, long-running work or monitoring, failure/recovery workflow,
substantive research/investigation, high risk, or independent review/validation.
Permissions, safety constraints, write scope, and a self-check plan must also be
known. Unknown signals do not qualify for DIRECT. DELEGATE
is required when any such nontrivial signal exists, including multiple
repositories, systems, or sources and named multi-step runbooks. A direct task
that reveals a delegation signal must be rerouted before its next business
action. The versioned result records ownership, topology, verification, rule,
reasons, limits, and any direct-bound escalation trigger.

The injected routing block includes the absolute bundled resolver path, the
workspace config path, and the complete compact request field inventory. The
controller sends one decision-request-v1 JSON object to
`execution_decision.py --config <routing.json>` on standard input and uses the
validated JSON result. The full request schema and example are documented in
[`skills/model-router/references/decision-contract.md`](skills/model-router/references/decision-contract.md).
One decision covers the same owner's declared reads, receipt, bounded edit,
and self-check. Resolve new business requests and separately owned stages;
reassess changes to configuration, inputs, scope, permissions, risk, or failed
validation before further work. A file or command is not itself a new stage.
Matched `evaluate` examples defer to the hard-signal gate; they do not conflict
with `direct`. Any matched `delegate` example still wins. See
[decision lifetime](docs/decision-lifetime.md) for the regression and fix.

A delegated decision resolves to `PARALLEL` only for multiple bounded,
independent, dependency-free tasks with disjoint write scopes. Any unknown,
dependency, shared state, or overlapping write scope resolves to
`ISOLATED_SERIAL`. Isolation describes a minimized packet and compact result
receipt; it does not erase parent history or provide a technical sandbox.
Depth, concurrency, retry, permission, safety, write-ownership, and verification
constraints apply to both direct and delegated execution. Configured numeric
limits are ceilings and must be lowered to the actual runtime capability; they
do not assert that a spawn API or a number of worker slots exists.

Only a DELEGATE route triggers worker capability discovery and model/effort
selection. If native spawn or wait/collect is unavailable, the controller
reports BLOCKED with the observed limitation. It must not fall back to doing
delegated work itself or create user-facing tasks as substitute workers.

Before every native spawn, the controller validates `dispatch-contract-v1`
against hash-bound spawn-schema and model-catalog evidence. Explicit selectors
must be exposed by the spawn schema. Inheritance requires a captured runtime
inheritance contract; omitted arguments or later child metadata do not prove
it. Unresolved placeholders and missing capability evidence block dispatch.

Controller packet validation checks identity, fields, completeness, consistency,
evidence references, and reported acceptance/validation status. The controller
self-checks its own stages and tracks overall verification status. Missing
worker evidence and substantive disagreements go back to workers. An
integration worker resolves file conflicts unless a bounded controller-owned
resolution stage independently passes DIRECT; the responsible stage owner
validates the integrated result.

Every dispatch also receives a deterministic user-visible name in the form
`<purpose>-<model>-<effort>`. The controller normalizes and validates the name
from the frozen task purpose and resolved routing inputs, passes it through a
native hyphen-capable `name` field when available, and writes the exact same
value as both `Worker name` and `Task ID` in every worker packet. An
underscore-only `task_name` receives a deterministic hyphen-to-underscore
transport adaptation, recorded separately as `Native task name`; it does not
replace the canonical Task ID. Invalid, oversized, or duplicate canonical and
adapted names are rejected. If native dispatch has neither supported naming
field, the packet Task ID and result remain the portable fallback; the native
worker-card title may still be platform-generated.

Router self-improvement, routing-policy review, evaluation design, and benchmark
selection require an independent reviewer separate from the author/implementer,
using the highest suitable available model. An implementation request must also
have an implementation worker; review advice alone does not complete it.

`SessionStart` emits a short skill/config entrypoint on startup and recovery,
including `source: compact`. `UserPromptSubmit` emits no context when the same
session/config path already received the current revision. Configuration or
instruction changes, missing session identity, or an unavailable cache cause a
fresh entrypoint. The skill still requires an ownership decision for every
request and applies meta-task review to semantic follow-ups.

`SubagentStart` emits a short worker-role override without controller config: the worker is authorized
and required to perform assigned analysis, repository inspection, edits, commands,
tests, and task validation within its bounded packet. Verification workers must
inspect the relevant files and run their assigned checks. Workers do not apply
the controller's capability-discovery or missing-delegation rules and must not
dispatch subworkers. Lack of native multi-agent tools is not a reason for a
worker to refuse its assignment; actual task/tool/permission blockers must still
be reported. User scope, read-only assignments, and permissions remain binding.
The primary agent must not relabel itself as a worker to avoid a required
delegation.

## Workspace Routing Configuration

Controller hooks load and validate the editable workspace file at
`.codex-model-router/routing.json`. A nonempty controller emission contains a
`ROUTING_CONFIG_BEGIN`/`ROUTING_CONFIG_END` block with file pointers and a config
digest, not the config contents, signal schema, or effective policy. Edits take
effect on the next event. The temporary per-session cache contains only hashed
identity and a revision signature; it never caches a routing decision.
See [context loading](docs/context-loading.md) for official guidance, recovery,
privacy, and measurement boundaries.

Discovery starts at the event `cwd`. An existing routing file at that directory
or any parent wins. If none exists, the closest parent containing a `.git` file
or directory is the initialization root. If there is no Git marker, the event
`cwd` is used. Discovery never shells out to Git.

The plugin bundles the canonical template at
`defaults/default-routing.json`. Both explicit init and lifecycle hooks copy
that template with exclusive creation only when the workspace file is absent.
They never overwrite an existing file.

For a project-facing manual setup, ask Codex **“Initialize Codex Model Router
in this project”**. The installed `initialize-router` Skill resolves the
installed plugin location itself and runs the bundled preflight against the
active project. You do not need to know or type a source-repository path. For
an explicit target, say **“Initialize Codex Model Router in
`C:\\work\\example`”** (or give an absolute POSIX path). The skill only uses a
target path explicitly provided by you.

There is no documented plugin slash-command capability in the current manifest
format, so this release deliberately exposes a discoverable Skill rather than
claiming `/codex-model-router-init` exists. The equivalent portable program is
`<installed-plugin-root>/scripts/init_router.py --workspace .`; it is intended
for the Skill or automation, not for users to locate by hand.

When the host supports plugin lifecycle hooks, the first `SessionStart`,
`UserPromptSubmit`, or `SubagentStart` event automatically creates the missing
file at the discovered project root, then parses and injects it. Use explicit
init and the live CLI activation gate when you want to establish that the
installed host actually executed the hook; synthetic smoke success alone is
not that evidence.

On success, init prints whether it created or validated the config, the actual
Python executable and version used for the smoke test, and the resolved config
path. It verifies Python 3.9+, standard-library runtime imports, the template,
workspace discovery, and config creation/loading. On Windows it runs every
configured `commandWindows` lifecycle command through `cmd.exe /d /s /c`, with
the installed plugin root supplied as `PLUGIN_ROOT` (the Codex-specific
lifecycle-hook runtime variable), and validates each event's
JSON output. This catches command parsing, variable expansion, quoting, PATH,
and interpreter failures. On POSIX it runs every event through the resolved
`python3` hook path. A script cannot diagnose a missing interpreter before it
launches, so `hooks.json` and the package validator also require the literal
`python` command on Windows.

Schema version 4 is a JSON object with exactly these fields (version 3 remains
supported with the legacy Terra behavior described below):

- `schema_version`: integer `4` for new configurations, or `3` for legacy files.
- `selection_principle` and `runtime_resolution`: non-empty strings.
- `execution_policy`: `default_mode` (`direct`, `delegate`, or `evaluate`),
  non-empty `direct_requires_all` and `delegate_if_any` arrays of supported
  machine-readable signals, `reroute_on_escalation: true`, explicit delegate
  topology rules, bounded depth/concurrency/retry limits, and verification
  minima. Required signal arrays are exact sets.
- `effort_guidance`: non-empty string guidance for `low`, `medium`, `high`, and
  `xhigh`, with optional `max` guidance. The bundled template includes `max`
  and reserves it for extreme cases.
- `official_sources`: a non-empty array of HTTPS URLs.
- `examples`: one to 64 objects with a unique lower-case hyphenated `id`, a
  non-empty `task_signals` string array, `execution_mode` set to `direct`,
  `delegate`, or `evaluate`, `preferred_model_class` set to `Astra`, `Sol`,
  `Terra`, or `Luna`, a `reasoning_effort` of `low`, `medium`, `high`, `xhigh`, or `max`,
  and a non-empty `rationale`.
  Legacy schema-v3 workspace files may still use `Terra`; the loader maps that
  advisory role to Sol in memory.

Obsolete schema v1 and v2 files are rejected rather than silently translated.
Regenerate or deliberately migrate them to schema v4. `direct` is an eligibility
hint subject to every direct criterion, `delegate` is mandatory, and `evaluate`
applies the structured semantic gate. These fields are machine-readable policy
inputs, not a claim that static config can completely classify arbitrary
natural-language tasks.

Precedence is: hard delegation signals first; matching examples override
`execution_policy.default_mode`; no match uses the global default. Among
matches, any `delegate` wins; otherwise `direct` wins over neutral `evaluate`,
and evaluate-only matches use the structured gate. A `direct` result from
either level remains subject to every direct criterion.

Model classes are preferences, not assumed runtime identifiers. The controller
resolves them against the current runtime catalog only after choosing DELEGATE.
The bundled model preferences reflect current Codex guidance.
[Codex model guide](https://developers.openai.com/codex/models)

| Role | Preferred selector | Compatibility fallback order | Workload |
| --- | --- | --- | --- |
| GPT-6.3 Astra | `gpt-6.3-astra` | `gpt-6.2-astra`, `gpt-6-astra` | Demanding architecture, debugging, design, research, and multi-tool work |
| GPT-6.2 Sol | `gpt-6.2-sol` | `gpt-6.1-sol`, `gpt-6-sol` | Everyday coding, technical discovery, documentation, triage, and review |
| GPT-6.1 Terra | `gpt-6.1-terra` | Choose by capability | Bounded visual reasoning, screen interaction, and natural writing |
| GPT-6 Luna | `gpt-6-luna` | Choose by capability | Focused, repeatable work |

Use the first eligible selector in order. It must support the requested
effort, input modalities, and tools in the current runtime. The Astra source-media
example guides worker selection for substantive acoustic or temporal judgment.
Fixed-rubric extraction at named timestamps can run directly when the controller
verifies access to the required media and tools and meets every direct criterion.
Give Astra a coherent hard stage and concrete checks it can run as it iterates.
Use `xhigh` for demanding hard stages and `max` only when exceptional difficulty
warrants it.

The worker contract uses fixed efforts from `low` through `max`. Persistent
mode is a Codex session control for sustained work and can use substantially
more tokens. [Codex long-running work](https://learn.chatgpt.com/docs/long-running-work)

Verify exact model prices against the current official
[API pricing](https://developers.openai.com/api/docs/pricing) before a paid
evaluation. Historical benchmarks carry the model IDs and rates for their
original runs. See the dated sources and local adoption steps in the
[model update note](docs/model-update-2026-12.md).

An existing workspace `routing.json` is not overwritten by an updated plugin.
Its schema-v3 `Terra` examples remain valid for compatibility; the loader
normalizes their preferred class to Sol in memory without rewriting the file.
To adopt Terra, back up and review the file, replace legacy Terra preferences
with Sol to preserve their old behavior, change the version to 4, then add the
new Terra examples and resolution guidance deliberately. See the
[Terra support note](docs/terra-support.md) for sources, migration and
evaluation limits.

The controller model is selected by Codex, not by this plugin. Codex's
[model selection guide](https://developers.openai.com/codex/models) documents
the desktop model picker or saved configuration when available. The
[configuration guide](https://developers.openai.com/codex/config-basic) documents
`model = "gpt-6-luna"` as a possible CLI or IDE default in personal or trusted
project `config.toml`. This plugin does not change either setting. GPT-6 Luna's
lower published API token price does not establish that it matches GPT-5.6
Terra on controller planning, routing, and result synthesis; a representative
matched evaluation is needed before recommending it as this plugin's controller
default.

The raw file limit is 32,768 bytes and its deterministic serialization must be
no more than 16,384 bytes. The complete hook JSON has a separate 4,096-byte cap;
handlers set a 1,500 approximate-token `additionalContextLimit`. These are
different units, and full configuration is never injected. Malformed,
schema-invalid, oversized, unreadable, or uncreatable config fails the hook or
init with a non-zero exit and an actionable diagnostic. There is no fallback to
bundled defaults once a workspace config exists, and input is never truncated.

## Local Installation

This repository includes a local marketplace entry at
`../../.agents/plugins/marketplace.json`. From the repository root, add the
marketplace to Codex if it is not already available:

```powershell
codex plugin marketplace add .
```

Restart the Codex desktop app, select the local marketplace, and install
**Codex Model Router**. Codex installs local plugins from the marketplace entry
at `./plugins/codex-model-router`.

## Trust Hooks

Plugin hooks are not trusted automatically. After enabling the plugin, start a
new Codex session and use `/hooks` to inspect and trust the three lifecycle
handlers. The hooks add developer context for `SessionStart`,
`UserPromptSubmit`, and `SubagentStart` only. Every handler invokes the bundled
`hooks/router_hook.py` program.

The manifest intentionally relies on Codex's documented default discovery of
`hooks/hooks.json`. If a future manifest adds an explicit `hooks` entry, that
entry replaces default-file discovery rather than extending it.

The non-Windows hook command requires `python3`. The Windows override requires
`python` on `PATH` and Python 3.9 or newer. The lifecycle hook reads Codex's
JSON payload as UTF-8 regardless of the Windows code page. Hook commands resolve
the installed root through the Codex-specific runtime-provided `PLUGIN_ROOT`.
Codex also sets `CLAUDE_PLUGIN_ROOT` for compatibility, but this plugin uses the
native Codex contract documented in the official
[hook documentation](https://learn.chatgpt.com/docs/hooks#plugin-bundled-hooks).
Ask Codex to initialize the router
in the project before trusting hooks when you want post-launch runtime,
template, workspace, config, and hook-smoke assumptions checked immediately.

## Offline Verification

The package uses only the Python standard library. From this plugin directory,
run:

```powershell
python scripts/validate_plugin.py
python -m unittest discover -s tests -v
```

The validation command checks package structure and synthetic lifecycle outputs
without a network connection or a live Codex session. Regression tests check
schemas v3/v4 and obsolete-version rejection, ownership/topology precedence,
escalation records, verification, deterministic worker naming, worker
responsibilities, and context size. These are
instruction-contract checks, not evidence of live-model compliance or savings.

For live behavioral validation, follow
[`docs/live-cli-validation.md`](docs/live-cli-validation.md). It specifies clean
workspaces and retained evidence for a trivial DIRECT task, a two-repository
DELEGATE task, and a DIRECT-to-DELEGATE escalation. The repository does not
claim those experiments have passed until their transcripts and artifacts are
captured from an installed plugin in clean Codex CLI sessions.

Earlier Codex CLI `codex exec` sessions failed the automatic activation gate
because the Windows hook command used `%PLUGIN_ROOT%` without a CMD expansion
step. The hook executor did not expand that variable. The Windows command now
invokes `cmd.exe /d /c` explicitly. A second issue made hook-created config
files unreadable to the Windows workspace sandbox; initialization now inherits
the workspace ACL on Windows. A fresh `codex exec` session on CLI
`0.155.0-alpha.16` created the config, resolved `DIRECT`, emitted `ROUTE:`
before reading the business file, and completed the read. Keep the live
activation gate for each installed version and environment.

## MVP Boundaries

- No MCP server, credential, network call, telemetry store, or user interface.
- No automatic primary-model change.
- No direct subagent dispatch, cancellation, or strict `PreToolUse` enforcement.

This is policy enforcement at the agent-instruction layer. Context injection
cannot erase history, technically intercept tool calls, create a sandbox, or
act as an OS/tool permission barrier. This plugin registers only the three context hooks above; it does not
install tool-denial hooks, alter permissions, or guarantee model compliance.
Codex supports separate tool hooks, but their coverage has exceptions and they
are not implemented here. See the official [hook documentation](https://learn.chatgpt.com/docs/hooks#tool-coverage).

Source edits do not update an already installed plugin or an active task's
loaded instructions. Reinstall the updated package through its configured local
marketplace, review any changed hook definitions, and use a new task to pick up
the new hooks, skill text, and bundled defaults. Reinstall does not replace an
existing workspace `routing.json`; edit or remove that file deliberately if you
want to adopt a newer template.

## Version-Bump Policy for Contributors

Every change under this plugin directory, including a new untracked source,
skill, hook, default, configuration, or documentation file, requires a fresh
strictly increasing SemVer release version before it is validated, reviewed, or
reinstalled. The plugin's version is its release identity; do not use a Codex
cachebuster or build metadata as a substitute. Run the dedicated bump command
from the repository root; do not hand-edit the marketplace entry:

```powershell
python plugins/codex-model-router/scripts/bump_version.py patch
codex plugin add codex-model-router@personal
```

Choose `patch` for a bug fix or small compatible change, `minor` for new
backward-compatible functionality, and `major` for a breaking change.
Pre-releases follow SemVer precedence (for example, `0.2.0-rc.1` is lower than
`0.2.0`). Build metadata is ignored for precedence, so a build-metadata-only change cannot
replace a release bump. `scripts/validate_plugin.py` enforces this against
`HEAD` for changed tracked and relevant untracked plugin content and reports
the changed paths when the manifest version is not strictly higher. Relevant Git-ignored plugin files fail with a
diagnostic, so an ignore rule cannot bypass the policy; only cache artifacts
(`__pycache__`, `.pytest_cache`, `.pyc`, and `.pyo`) are excluded.
Release/CI validation should compare the change target explicitly, for example
`python scripts/validate_plugin.py --baseline origin/main`. Generated cache
files are ignored. An unpacked source archive with no Git baseline cannot be
compared, so run the policy from a Git checkout when enforcement is required.
The repository pull-request workflow runs the validator against the target
merge-base and runs the plugin and evaluation test suites. It is read-only and
does not require secrets, including for fork pull requests.
