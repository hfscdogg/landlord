# Build checklist — Livewire System Designer

Build order is **by risk**, not document order: do the thing that could break the
architecture first. Keep each thread short and single-purpose (anti-rot). Files
this repo owns are noted per step.

Legend: `[ ]` todo · `[~]` scaffolded/partial · `[x]` done

---

## Thread 1 — D-Tools API Spike  ← DO THIS NEXT
Riskiest unknown; gates every custom-tool schema in `agents/controller.agent.yaml`.

- [ ] Create an Opportunity via `POST` (returns non-null id)
- [ ] Populate a draft Quote from the **standard Quote Template**
- [ ] Confirm the Quote stays in **Draft** state on creation
- [ ] Confirm how reusable **product chunks** (packages/assemblies) are written
- [ ] Read the quote back; record exact field names + the **quote-state enum**
- [ ] Resolve every `TODO(spike)` in `agents/controller.agent.yaml`
      (`get_quote`, `set_quote_state.state`, line-item shape, SMS provider)

Constraints: agent system owns the record only through Draft. **API key lives in
your environment — never in a prompt or log.**
Done when: an opportunity + draft quote exist via the API, Draft behavior is
confirmed, and the custom-tool schemas are updated from verified field names.

---

## Thread 2 — Intake Plumbing
Forgiving intake: messy email + MMS → one normalized object
`{ sender_identity, raw_text, image_attachments, timestamp }`.

- [ ] Email (intake address) + MMS (e.g. Twilio) both supported
- [ ] Fragment buffering window stitches multi-part sends into one project
- [ ] Soft "anything else, or should I get started?" gate (proceeds if quiet)
- [ ] Identity resolution against the rep roster (unknown sender → "who is this")
- [ ] Confirm image resolution survives MMS compression (read a model # off a panel)
- [ ] Wire the inbound webhook that feeds the normalized object to the session

Constraint: forgiving above all; never hold a project hostage over a missing reply.

---

## Thread 3 — Controller + Learner Thin Slice
First runnable pair on Managed Agents.

- [x] Controller agent scaffolded — `agents/controller.agent.yaml` (verbatim prompt)
- [x] Environment scaffolded — `environments/livewire-cloud.environment.yaml`
- [ ] Apply both via `ant` CLI; capture `AGENT_ID` + `ENV_ID` (see README)
- [ ] Write the **Learner** system prompt + `agents/learner.agent.yaml`
      (tools: Drive MCP read + D-Tools create/populate; confirm Drive MCP URL)
- [ ] Define the Controller↔Learner input/output contract
- [ ] Add Learner to the Controller's `multiagent` roster via `agents update`
- [ ] Python runtime driver: `sessions.create` → stream-first → kickoff
      `user.message` → handle `agent.custom_tool_use` (D-Tools/SMS host-side,
      echo `session_thread_id`) → break on terminal idle/terminated
- [ ] Smoke-test against a real past intake

Constraints: hybrid start-design gate (small checklist floor + judgment, assume
and flag the rest). Ownership boundary holds.

---

## Thread 4 — Antagonistic Roster
Add Feedback, Critic, Reflector so the system protects the house.

- [ ] System prompts + agent YAMLs for Feedback / Critic / Reflector
- [ ] Input/output contracts for each
- [ ] Controller "ready vs iterate" decision logic
- [ ] Extend the Controller `multiagent` roster via `agents update`
- [ ] Controller promotes past Draft ONLY after all three pass

Constraint: hard-nosed gatekeeper on output, never a bottleneck on intake.

---

## Thread 5 — Efficiency Engine (separate track, offline)
Bottom-up discovery of reusable product chunks from the Drive history corpus.
Needs `pip` (clustering libs) — its own environment, **not** the agent sandbox.

- [ ] Clustering approach over historical projects
- [ ] Define "essentially the same bundle" (similarity threshold)
- [ ] Human-in-the-loop redirection that captures the *reason* for each steer
- [ ] Output: ranked candidate chunks, each with supporting data

Constraint: common ≠ good. Candidates only; capture the reason behind every steer.

---

## Thread 6 — Validation Against Gold-Standard History
Prove the full roster before any live deal.

- [ ] Feed past intakes through the full roster
- [ ] Tag the **gold-standard** subset (projects worth repeating)
- [ ] Scoring: designer blind eyeball (primary) · product overlap (diagnostic)
      · price-in-range (guardrail)
- [ ] Flag the danger case: price matches but product overlap is low
- [ ] (Optional) wire an auto-grading **Outcome** for the automatable criteria
      (structural checks + price/overlap); the eyeball test stays human

Constraint: benchmark against the gold-standard subset only.

---

## Open questions to close as you go
- [ ] Internal-layer sink for `log_internal_record` (Drive folder / dashboard / DB)
- [ ] Exact Google Drive MCP server URL (Learner) — add to allow-list if pinning
- [ ] SMS provider + inbound webhook (Thread 2)
- [ ] Skills: none for the Controller; `pdf` may be wanted later for a
      customer-facing proposal export — revisit
- [ ] Concrete rubric thresholds (price-range %, overlap target) before Thread 6
