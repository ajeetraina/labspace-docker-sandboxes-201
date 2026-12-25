# Clean up and next steps

## Clean up

Remove the environment's sandbox:

```bash no-run-button
sbx env rm --force
```

Remove the sandboxes you made by hand:

```bash no-run-button
sbx rm --force claude-playwright req-echo-test hello-go acme-skills-demo acme-auth acme-payments
```

The kit folder from the exercise, and the screenshot from lesson 1:

```bash no-run-button
rm -r my-first-kit
rm -f hello.png
```

And the demo token:

```bash no-run-button
sbx secret rm acme-deploy -f
```

```bash no-run-button
sbx ls
```

The **binding** you approved in lesson 5 stays in `~/.config/sbx/credentials.yaml`,
so you aren't asked again. Without the `acme-deploy` secret it does nothing; to
remove it too, delete the `acme-deploy:` entry under `bindings:` in that file.

The kit you pushed stays in your Docker Hub namespace — delete the `acme-api`
repository there if you don't want to keep it.

## 🎉 You finished Docker Sandboxes 201

✅ You can now:

- add a ready-made **kit** to a sandbox;
- read every line of a v3 kit file;
- author a **mixin** kit — a tool plus the network rule it needs — and build it
  with `docker buildx`;
- put a **runtime** in the box, with install-phase hooks and pinned versions;
- ship **skills** and **context** so agents know your team's conventions;
- let an agent use a **credential** it can never read, scoped by method and path;
- make kits **configurable** with arguments and capture them in `sbxenv.yaml`;
- **publish**, validate with `kit-tck`, and **sign** a kit.

## Where to go next

**Docker Sandboxes 301 — Cloud & the Agentic Platform:** take the same sandbox
to Docker's cloud, enforce network policy at the edge, give agents MCP tools,
and run declarative cloud environments.

Docs: [Kits](https://docs.docker.com/sandboxes/kits/) ·
[Kit authoring](https://docs.docker.com/sandboxes/kits/author/) ·
[sandbox-kit-spec](https://github.com/docker/sandbox-kit-spec).

🎉 Well done! Press **Ctrl+C** in the terminal where you ran `start-labspace.sh` to
stop the Labspace.
