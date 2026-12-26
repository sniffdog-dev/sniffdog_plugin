---
name: check
description: Find out what is wrong in the Kubernetes cluster and why, read-only. Use when the person asks what is broken, why pods are pending or crashing, why a name does not resolve or traffic does not arrive, or whether the cluster is healthy.
---

Call `check_cluster`. Leave `namespace` and `area` empty unless the person named one.

Then tell the person, in a few plain sentences:

1. **What is broken**, the worst first: the title, the likely cause and the next step, as the tool gave them.
2. **What was not checked**, if there is anything, and why. That is unknown: never call it healthy.
3. Nothing found: say how many checks were made, and that these checks don't show everything.

The tool only reads. If the person wants something changed, show the command or the change and let them decide.

**The tool is missing.** It starts with `uvx`, which comes with uv (https://docs.astral.sh/uv/). If `uvx --version` fails, tell the person to install
uv and restart Claude Code. Don't install it yourself without a yes.
