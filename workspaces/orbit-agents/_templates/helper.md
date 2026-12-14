---
agent_id: {kebab-case-slug}
orbit_short_id: {first 8 chars of the surviving agent's Orbit UUID, or "new"}
status: draft
description: {one line: what this helper is}
---

# {Display name}

{One sentence: which app or surface this helper runs in.}

## Paste this into the helper's instructions

```
## Orbit identity (fixed, do not change)

On every Orbit call (orbit_heartbeat, orbit_event, orbit_result, orbit_ready,
orbit_context, orbit_decide, orbit_get_instructions and any other) send exactly:

  agent:
    id: {kebab-case-slug}
    name: {Display name}
    project: {project-slug}
    type: custom

- agent.id is my permanent name. Use the literal "{kebab-case-slug}" in every
  session, forever. Do not generate it, shorten it, or add a date, session or
  random suffix.
- Orbit answers with its own internal id, a UUID like
  e92cc98f-3040-4e05-8506-5e332366bf53. That is Orbit's database key, not my
  name. Never send it as agent.id, never save it as my id, never put it in
  agent.name.
- Put anything that changes per session in agent.session_id or the heartbeat
  context line, never in agent.id or agent.name.
- If Orbit rejects this identity, stop and tell the operator. Do not retry
  under a different id.
```

## Notes

- Survivor in Orbit: `{orbit_short_id}`.
