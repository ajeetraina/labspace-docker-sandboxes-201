# Build your first kit

> ⏱️ ~20 min · In the last lesson you *used* a kit. Here you *author* one — the smallest
> useful kit, built and run.

> **How this lab works.** The **Terminal 1** and **Terminal 2** tabs are a real
> terminal **on your own machine**, opened in the folder you cloned. `sbx` runs
> each sandbox in a microVM on your machine, which can't nest inside a container —
> so every command here runs there, for real. Copy each command into a terminal
> tab. You need `sbx` (signed in) and Docker with `buildx`.

A **kit** is how you change what's inside a sandbox without hand-building an
image. It's an ordinary OCI image carrying files, plus a **descriptor** that
declares typed *capabilities* — network rules, credentials, agent skills,
setup hooks. There are two kinds:

- a **workload** — a complete root filesystem + launch command. Exactly **one**
  per sandbox (e.g. `sbx/shell`, or an agent like `claude`).
- a **mixin** — overlays files and permissions onto a workload. **Zero or more**,
  and they compose.

```mermaid
flowchart LR
  subgraph SRC["Kit sources (OCI images)"]
    W["🧱 workload<br/>sbx/shell:1.1.0<br/>(rootfs + launch)"]
    M1["➕ mixin<br/>./req-echo<br/>(tool + net rule)"]
    M2["➕ mixin<br/>claude-mixin<br/>(the agent)"]
  end

  COMPOSE{{"sbx run — compose"}}
  BOX["📦 Sandbox · microVM<br/>one workload + its mixins, merged"]

  W --> COMPOSE
  M1 --> COMPOSE
  M2 --> COMPOSE
  COMPOSE --> BOX
```

## The kit you'll build: `req-echo`

A mixin that adds one tiny tool (`req-echo`, which echoes an HTTP request back so
you can see what a client sent) **and** the one network host it needs. All the
kits for this lab are in the `project` folder:

```bash no-run-button
cd project
ls
```

Read the descriptor:

```bash no-run-button
cat -n req-echo/req-echo.yaml
```

### Line by line

The numbers match the output of `cat -n`.

| Lines | Part | What it does |
|---|---|---|
| 1 | `syntax` | Picks the v3 kit builder. It must be the first line. |
| 2 | `schemaVersion` | The kit format version. Always the text "3", with quotes. |
| 3 | `kind` | This kit is a mixin. It adds to a workload. |
| 4 | `displayName` | The name people see. It is only a label. |
| 5 | `description` | One line that says what the kit does. |
| 7 | `capabilities` | The list of things this kit asks the sandbox for. |
| 8 | `type` | Ask for network access. @1 is the version of this capability. |
| 9 | `config` | The settings for this one capability. |
| 10 | `runtime` | These rules apply while the agent is working. |
| 11 to 12 | `allow` | The only site this kit opens: httpbin.org. |
| 14 | `type` | Add instructions that the agent can read. |
| 15 | `config` | The settings for this capability. |
| 16 | `content: \|` | The \| means the next lines are plain text, kept as written. |
| 17 to 19 | `the text` | How to use the tool. The agent finds it through its CLAUDE.md or AGENTS.md. |

The `@1` after a capability name is the version of that capability. It is not the
kit format version, and it is not the `sbx` version.

The first line is a magic comment: the descriptor **is** the build input, the way
a `Dockerfile` is. Validation is **strict** — an unknown field fails the build.
The tool itself is a short script (`req-echo/req-echo.sh`), copied into the image
by `req-echo/req-echo.dockerfile`.

## 1. Validate the kit with `docker buildx`

Building the descriptor validates it and produces the kit image:

```bash no-run-button
docker buildx build -f req-echo/req-echo.yaml -t req-echo:dev req-echo/
```

> Try breaking it: rename `allow:` to `alow:` and rebuild — the frontend rejects
> the unknown field. Fail-closed, by design. (Put it back before moving on.)

## 2. Run a sandbox with your kit

Compose it onto the `sbx/shell` workload:

```bash no-run-button
sbx run sbx/shell:1.1.0 --name req-echo-test --kit ./req-echo
```

`sbx run` drops you into a shell **inside the sandbox**. Try the tool the kit
added:

```bash no-run-button sandbox=req-echo-test
req-echo 'orders?status=open'
```

httpbin echoes back what it received — the query string shows up under `args`.
Now a host the kit did **not** allow:

```bash no-run-button sandbox=req-echo-test
curl -sS https://postman-echo.com/get
```

The tool **works** and the one host it allowed (`httpbin.org`) is reachable —
but `postman-echo.com` stops at the proxy with **`Approval required`**, waiting
for *your* say-so. The kit carried the tool **and** the policy that tool needs,
together.

Type `exit` to leave the sandbox (it keeps existing — you'll clean up at the end).

----

**You authored a kit.** Next: put a whole language runtime in the box — and meet
the three phases where a kit can act. →
