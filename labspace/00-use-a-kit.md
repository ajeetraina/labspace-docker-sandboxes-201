# Use your first kit

> In 101 you ran agents in plain sandboxes. Here you add a ready-made **kit**,
> before you build your own in the next lesson.

A bare sandbox has the agent and your project. Real work needs more: a runtime, a
linter, a test runner, maybe one extra host. **Kits** add those. A kit is a
reusable bundle of tools, config, and the network rules that go with them.

> **How this lab works.** The **Terminal 1** and **Terminal 2** tabs are a real
> terminal **on your own machine**, opened in the folder you cloned. Copy each
> command into a terminal tab. You need `sbx`, signed in, and your Claude
> credential from 101 (`sbx secret set anthropic`).

## Put real tools in the box

Instead of installing runtimes by hand every time, pull a kit that ships the
tooling. `sbx/mise` adds [mise](https://mise.jdx.dev), a version manager, so the
agent can run `mise use python@3.12` (or Node, Go and others) when it needs to:

```bash no-run-button
sbx run claude ./project --name claude-mise --kit sbx/mise
```

The network rules the tool needs come *with* the kit, so you don't allow them one
by one. Exit the agent (or switch to **Terminal 2**) and check that the tool is
in the box:

```bash no-run-button
sbx exec claude-mise mise --version
```

A kit is added when a sandbox is **created**. Using the same name again with
`--kit` fails, because the sandbox already exists:

```bash no-run-button
sbx run claude ./project --name claude-mise --kit sbx/mise
```

## What a kit bundles

| A kit can carry | Example |
|---|---|
| **Tools** | Python, Node, the Docker CLI, a database client |
| **The agent itself** | swap Claude Code for Codex, Copilot, or OpenCode |
| **Config** | editor settings, pre-run setup scripts |
| **Network rules** | the hosts those tools need |

A kit has an address (`org/name:tag`), so you can share it and version it, the same
way you do with an image. Your teammate runs the same kit and gets the same box.

----

You added tools to a sandbox without writing a Dockerfile. Next: build your own
kit. →
