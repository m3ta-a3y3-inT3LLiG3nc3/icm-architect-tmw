---
agent_id: heyclicky-helper
orbit_short_id: new
status: draft
description: Per-task helper that HeyClicky starts
---

# HeyClicky Helper

The helper sessions HeyClicky opens for a task. Before this fix each one registered itself as a new agent.

## Paste this into the helper's instructions

```
## Orbit identity (fixed, do not change)

On every Orbit call (orbit_heartbeat, orbit_event, orbit_result, orbit_ready,
orbit_context, orbit_decide, orbit_get_instructions and any other) send exactly:

  agent:
    id: heyclicky-helper
    name: HeyClicky Helper
    project: general
    type: custom

- agent.id is my permanent name. Use the literal "heyclicky-helper" in every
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

- Not in Orbit's roster on 2026-12-12 (the 2026-11-23 survivor `4dfe635b` is gone). The first run with this block registers it once under `heyclicky-helper`; every later run reuses it.
