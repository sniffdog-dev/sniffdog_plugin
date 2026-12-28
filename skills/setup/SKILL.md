---
name: setup
description: Check that Sniffdog is installed and connected, and fix what isn't. Use when the sniffdog tools are missing or failing, or the person asks how to set Sniffdog up in Claude Code.
disable-model-invocation: true
allowed-tools: Bash(sniffdog doctor --plugin), Bash(sniffdog --version)
---

Run `sniffdog doctor --plugin` and tell the person what it found.

- **The command isn't found.** Sniffdog isn't installed here. Tell the person, and give them two options:
  - Install it themselves with the command from https://github.com/sniffdog-dev/sniffdog_plugin#set-it-up, then log in
    with `sniffdog login`: the first login starts a free trial (5 tested fixes within 7 days, no card). Or they log in with an invite.
  - Use the free plugin in the meantime. It finds what's wrong but doesn't test fixes: `/plugin install sniffdog-check@sniffdog`.

  Don't look for Sniffdog anywhere else.
- **A line starts with ✗.** That is something to fix, and the line under it says how. Relay it as it is.
  These are steps for the person (connecting `kubectl` to a cluster, logging in to their cloud,
  installing Prometheus), not for you to run.
- **A line starts with !.** It works, with a limit that the line names, such as "can investigate, but can't create the
  copies a fix is tested on". Say the limit in one sentence. What is listed as not set up is optional: leave it out.
- **Every line is ✓.** Check that the sniffdog tools (`check_workload`, `submit_fix`, `ask_person`, `get_verdict`) are
  available to you. If they aren't, ask the person to run `/mcp` and reconnect `sniffdog`.

No model key is needed for the plugin: you do the investigating. Sniffdog finds the cluster from the
current kubeconfig context, and finds its Prometheus by itself.

End with one line per check: what passed, and the one thing to fix if anything failed. Then mention the
plugin's options, which they can change with `/plugin`, then sniffdog, then configure:
- **Cluster guard**: auto (default), block, ask or off. It covers shell commands and Kubernetes MCP servers.
- **Decide in the chat**: on (default) shows a fix's test in a dialog; off leaves it to a terminal
- **Night mode**: on (default) keeps you short and calm between midnight and 6:00
- **Agent name**: what your fixes are recorded under on the scorecard
- **Work in sight of your team**: on (default) or off; only on the Team plan
- **Team address** and **Team agent key**: only on the Team plan (https://sniffdog.dev/pricing), and only with Sniffdog
  Team installed on this machine (`sniffdog team install`); `sniffdog doctor` says whether it is
