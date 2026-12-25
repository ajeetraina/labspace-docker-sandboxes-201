# Docker Sandboxes 201 — Kits

Use a ready-made kit, then author your own Docker Sandbox kits — package a tool and its network rule, put a language runtime in the box, give agents reusable skills, connect to services without exposing credentials, make kits configurable, capture them in sbxenv.yaml, and publish and sign them.

A hands-on [Labspace](https://github.com/dockersamples/labspace-starter) for
[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) (`sbx`). Part of the
**Docker Sandboxes 101 → 201 → 301** path on [dockerworkshop.com/labspace](https://www.dockerworkshop.com/labspace/).

## Why this Labspace is different

`sbx` runs each AI agent in its own **microVM**, and a microVM can't nest inside a
container. So the Labspace's terminal tabs are **a real terminal on your machine**
([ttyd](https://github.com/tsl0922/ttyd), started by `start-labspace.sh` and
listening on `127.0.0.1` only), and every command runs there, for real. The
instructions panel is the standard Labspace interface.

## Prerequisites

- Docker Desktop (or Docker Engine with Compose v2.39+)
- The `sbx` CLI, signed in (`sbx login`). macOS: `brew install docker/tap/sbx`
- `ttyd`. macOS: `brew install ttyd` · Ubuntu/Debian: `sudo apt install ttyd`
- An Anthropic account or key for Claude Code (lesson 1, `sbx secret set anthropic`).
- Docker with `buildx`, and a Docker Hub account you can push to (lesson 7).
- `kit-tck` from the [sandbox-kit-spec releases](https://github.com/docker/sandbox-kit-spec/releases) (lesson 7).

## Start

```bash
git clone https://github.com/ajeetraina/labspace-docker-sandboxes-201
cd labspace-docker-sandboxes-201
bash start-labspace.sh
```

Open **http://localhost:3030**. Press **Ctrl+C** in that terminal to stop it.
Only one Labspace can run at a time (they share ports 3030 and 8085).

## Lessons

1. Use your first kit
2. Build your first kit
3. Add tools and runtimes
4. Give your agents reusable skills
5. Connect to services without exposing credentials
6. Make your kits configurable
7. Publish and share your kits
8. The v3 kit file on one page
9. Clean up and next steps

## Tested

> Lesson 1 (now with `sbx/playwright`), the line-by-line tables and lesson 8 were added
> after the last full run on a Mac. The kit files were checked with the v3 spec parser. Run
> the host test again to refresh the report.

Every command in the other lessons was run for real, in order, on a Mac with
`labspaces/sbx/test_host.py` from the
[docker-workshop](https://github.com/ajeetraina/docker-workshop) repo. See
[HOST-TEST-REPORT.md](HOST-TEST-REPORT.md) for each command and its output, and
[host-test.yaml](host-test.yaml) for the reviewed exceptions (interactive steps
the test ran non-interactively).
