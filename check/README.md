# Check your cluster with Claude Code

Ask Claude "what's wrong with my cluster?" It runs about 80 checks on your nodes, DNS, networking, storage, rollouts and pods, then tells you what's
broken, the likely cause and what to do next.

```
/plugin marketplace add sniffdog-dev/sniffdog_plugin
/plugin install sniffdog-check@sniffdog
```

You need [uv](https://docs.astral.sh/uv/) and git. The first start takes a little longer, because the plugin downloads the checker.

## Is it safe to run on production?

It's read-only: it sends GET requests to the Kubernetes API and never asks for Secrets. It uses your own kubeconfig, so it sees what you're allowed to
see. If something is off limits, Claude tells you that part wasn't checked.

## Where does my data go?

The checker sends nothing to us. Its findings go to Claude, like anything else in your conversation.

## What about fixing things?

This plugin stops at the diagnosis. [Sniffdog](https://sniffdog.dev) picks up from there: it tests a fix on a copy of your service before you ship it.

[Source code](https://github.com/sniffdog-dev/SniffDog), Apache-2.0
