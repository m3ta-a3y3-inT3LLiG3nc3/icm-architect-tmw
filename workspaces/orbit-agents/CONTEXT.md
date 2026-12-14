# Orbit agents: the identity rule and the record shape

## Why this workspace exists

Orbit keys an agent on the `agent.id` the caller sends. Same `agent.id`, same agent; new `agent.id`, new agent. Orbit's replies also carry its own internal `id` for the agent (a UUID such as `e92cc98f-3040-4e05-8506-5e332366bf53`). Desktop helpers (HeyClicky, OpenClicky, Notebook Studio) were remembering that UUID and sending it as their `agent.id` the next session. Orbit saw an unknown id and registered a new agent, whose UUID became the next session's id, and so on. The 2026-11-23 cleanup found 41 agents made this way, many named after the previous agent's UUID (for example `E92cc98f 3040 4e05 8506 5e332366bf53`).

The fix is to stop letting a helper choose or remember its id. A person writes one fixed slug per helper in its record here, and the helper's instructions carry it as a literal.

## The rule

1. `agent.id` is a lowercase kebab-case slug, written once in the helper's record, and sent unchanged on every Orbit call in every session.
2. A helper never derives `agent.id` from anything: not from Orbit's reply, a date, a session, a hostname or a random value.
3. Orbit's internal `id` (UUID) is never sent as `agent.id` and never used in `agent.name`.
4. Per-session detail goes in `agent.session_id` and the heartbeat `context`, never in `agent.id` or `agent.name`.
5. `agent.name` and `agent.project` stay the same every session too, so the dashboard stays readable.

## Record shape

Each file in `helpers/` is a copy of [_templates/helper.md](_templates/helper.md). Frontmatter: `agent_id` (the slug), `orbit_short_id` (first 8 characters of Orbit's UUID for the surviving agent, for matching only), `status` (`pinned` = block written and pasted, `draft` = block written, not yet pasted, `retired`), `description`.

Lifecycle: `draft` → `pinned` (after the block is pasted and one session shows no new agent) → `retired` (the helper is gone).

After adding or changing a record, rebuild the index: `python3 -I _tools/index.py helpers`.

## Check

A record passes when all of these hold, checked by a person:

- `agent_id` in the frontmatter matches the `id:` line in the paste block, character for character.
- `agent_id` is a slug, not a UUID and not a session-like value.
- After pasting, the operator runs the helper twice and `orbit_list_agents` shows no new agent with that name. Only then does `status` become `pinned`.

## Out of scope

Retiring agents in Orbit. That is the operator's call, made by hand in Orbit, from the latest audit in `audits/`. Nothing here deletes anything.
