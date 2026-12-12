# scripts — optional checking and indexing tools

Purpose: standard-library Python 3 that a workspace copies into its own `_tools/` folder. The scripts turn the method's checks into commands. An agent without a shell can skip them and do the same checks by hand.

What belongs here: small, dependency-free scripts that a workspace runs from its root as `python -I _tools/<script>.py`. Each script's docstring is its manual; keep it current.

| Script | What it does |
|---|---|
| [links.py](links.py) | lists every relative link and contract input path that does not resolve; exit 1 if any. `--graph FILE` also writes the graph |
| [viz.py](viz.py) | draws one or more `links.py` graphs into a single interactive `viz.html` |
| [index.py](index.py) | writes `_index.md` in each named folder, one line per note, from the notes' frontmatter |
| [quotes.py](quotes.py) | checks every quoted line against its raw source and keeps keep-out phrases out of a bundle |

Don't rename a script without updating `../SKILL.md` and `../README.md`: workspaces and instructions refer to these by name.
