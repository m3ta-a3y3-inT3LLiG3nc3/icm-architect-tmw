---
agent_id: openclicky
orbit_short_id: 7068eb5c
status: draft
description: OpenClicky desktop agent
---

# OpenClicky — Desktop Agent

The OpenClicky desktop app's own agent.

## Paste this into the helper's instructions

```
## Orbit identity (fixed, do not change)

On every Orbit call (orbit_heartbeat, orbit_event, orbit_result, orbit_ready,
orbit_context, orbit_decide, orbit_get_instructions and any other) send exactly:

  agent:
    id: openclicky
    name: OpenClicky — Desktop Agent
    project: general
    type: custom

- agent.id is my permanent name. Use the literal "openclicky" in every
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

- Survivor in Orbit: `7068eb5c` (`openclicky`, paused, 10 runs, last run 2026-11-23). Koda Operator (`openclicky-codex`, `2604a2e3`) is a separate agent with 0 runs; see the latest audit.
