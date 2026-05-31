# Livewire System Designer — Managed Agents build

Multi-agent "System Designer" on **Claude Managed Agents**. A sales rep's messy
project intake becomes a reviewed scope of work, staged as a **draft quote in
D-Tools Cloud**, and only promoted past Draft once an antagonistic review roster
signs off. ("Voltron": small single-purpose agents combine into something more
capable than one monolith.)

This repo is the **durable memory / control-plane config**. Planning lives in two
Google Docs (keep them as the source of truth):

- `System_Designer_Agent_Outline` (revision 4) — architecture & workflow
- `System_Designer_Kickoff_Briefs.md` — per-thread seeds + the **verbatim
  Controller system prompt** (baked into `agents/controller.agent.yaml`)

## Where things stand

The **Controller** (the coordinator) is scaffolded and ready to create
standalone. Its verbatim system prompt, name, and model are verified. The only
unverified pieces are the **D-Tools custom-tool field names** (marked
`TODO(spike)`), which the D-Tools API spike resolves. The review roster
(Learner / Feedback / Critic / Reflector) does not exist yet and is added to the
Controller later via `agents update` — see `BUILD_CHECKLIST.md`.

## Layout

```
agents/
  controller.agent.yaml          # System Designer Controller (verbatim prompt + custom tools)
environments/
  livewire-cloud.environment.yaml # locked-egress sandbox shared by the session
BUILD_CHECKLIST.md               # Threads 1-6, mapped to done-criteria + files
README.md
```

## Architecture decisions locked in (from onboarding)

- **Tools are per-agent.** `tools` / `mcp_servers` / `skills` live on the agent
  object. In a multiagent session each roster agent runs in its own thread with
  its own tools. Scope tightly; don't blanket-enable. The Controller is a pure
  router — no prebuilt `agent_toolset`, only its custom tools.
- **Networking is per-session (per-environment).** One environment, one
  container, shared by all roster agents. The allow-list is the union of every
  agent's *container-side* needs.
- **D-Tools + SMS are client-side custom tools.** When the Controller calls one,
  the session emits `agent.custom_tool_use`; the **orchestrator** (the process
  holding the Anthropic key) executes the D-Tools/SMS call host-side and returns
  `user.custom_tool_result`. The sandbox never sees the API key, and those hosts
  are **not** in the environment allow-list. (Vaults only hold *MCP*
  credentials; there are no container env vars — so this is the correct way to
  keep the D-Tools key host-side.)
- **Model:** bare string `claude-opus-4-8`.
- **Ownership boundary:** the agent system owns the opportunity + draft quote
  through validation, up to promotion. After promotion, D-Tools is the system of
  record and the agents stop writing.

## Apply (control plane — run once, save the IDs)

Install/auth the `ant` CLI first (`ant auth login`; key in `ANTHROPIC_API_KEY`).

```sh
# Environment (reusable across agents)
ENV_ID=$(ant beta:environments create \
  < environments/livewire-cloud.environment.yaml --transform id -r)

# Controller agent (create once; store the id)
AGENT_ID=$(ant beta:agents create \
  < agents/controller.agent.yaml --transform id -r)

echo "ENV_ID=$ENV_ID"
echo "AGENT_ID=$AGENT_ID"   # persist these (config/.env/secrets manager)

# Later, to change the Controller (new version; do NOT re-create):
#   ant beta:agents update --agent-id "$AGENT_ID" --version <N> \
#     < agents/controller.agent.yaml
```

Do not call `agents create` on every run — that orphans agents and defeats
versioning. Create once, reference `AGENT_ID` from every session.

## Runtime (data plane — every run, in your app)

Sessions are driven from application code (Python recommended). Per run:
`sessions.create(agent=AGENT_ID, environment_id=ENV_ID)` → open the event stream
**before** sending the kickoff → send the normalized intake as a `user.message`
→ handle `agent.custom_tool_use` (D-Tools/SMS, host-side) → loop until
`session.status_terminated` or `session.status_idle` with a terminal
`stop_reason`. This code comes in **Thread 3** (Controller + Learner thin slice),
once the spike has verified the D-Tools schemas.

## Next step

Run the **D-Tools API spike (Thread 1)** in a fresh, focused thread — it's the
riskiest unknown and it gates the custom-tool schemas above. Seed it with the
Thread 1 brief from `System_Designer_Kickoff_Briefs.md`. The API key stays in
your environment, never in a prompt or log.
