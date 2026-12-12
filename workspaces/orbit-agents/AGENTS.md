# Orbit agents

Fixed Orbit identities for the desktop helper agents, and the audits that check Orbit's roster against them. What leaves this workspace is a paste-ready instruction block per helper.

## Where things live

| Folder | What it holds |
|---|---|
| [CONTEXT.md](CONTEXT.md) | the identity rule, the record shape, and how a record is checked |
| `helpers/` | one record per helper: its fixed `agent.id` and the block to paste into it |
| `audits/` | dated read-only snapshots of Orbit's roster, with duplicates to retire |
| `_templates/` | `helper.md`: a new helper record is a copy of this |
| `_tools/` | `index.py` rebuilds `helpers/_index.md`; `links.py` checks links |

## Route by what just happened

| If | Go to | Then stop at |
|---|---|---|
| a helper keeps showing up as a new agent in Orbit | its record in [helpers/](helpers/_index.md) | the block is pasted into the helper's instructions |
| adding a new helper | copy [_templates/helper.md](_templates/helper.md) into `helpers/` | the record passes the check in CONTEXT.md |
| cleaning up the roster | the latest file in `audits/` | the operator retires agents by hand in Orbit |
| asked for status | [helpers/_index.md](helpers/_index.md) | report each helper's status line |

## The one rule

`agent.id` is a helper's permanent name and is written in its record by a person. Orbit's internal `id` (a UUID) is never used as a name.
