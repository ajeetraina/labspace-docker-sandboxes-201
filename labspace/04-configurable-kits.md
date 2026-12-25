# Make your kits configurable

> ⏱️ ~20 min · Turn a single-use kit into one that serves many projects — then
> capture the whole setup in `sbxenv.yaml`.

Hardcoding `team: payments` and `staging` into a kit means every team forks it.
**Kit arguments** fix that: the kit *declares* named values, and the sandbox
*answers* them at creation time. You reference them with `${{ kit.args.name }}` —
deliberately distinct from shell `$VAR`.

The `acme-api` kit already declares two:

```bash no-run-button
grep -A11 '^args:' acme-api/acme-api.yaml
```

`team` is required and checked against a pattern; `environment` has a default,
an exact accepted set (`enum`), and an `env:` mapping that also exposes it inside
the sandbox as `ACME_ENV`.

## 1. Create a sandbox with a kit argument

Try it **without** `--kit-arg team=...` first. Because `team` is `required`,
creation refuses — with the exact message and the fix:

```bash no-run-button
sbx create sbx/shell:1.1.0 --name acme-payments --kit ./acme-api
```

Validation happens *before* the box is built, so a bad value never reaches
runtime. Now answer it:

```bash no-run-button
sbx create sbx/shell:1.1.0 --name acme-payments --kit ./acme-api --kit-arg team=payments
```

`team` came from your flag; `environment` fell back to its `default`, and its
`env:` mapping exported it into the sandbox:

```bash no-run-button
sbx exec acme-payments printenv ACME_ENV
```

All from one unchanged kit. (Build-phase args use `buildArg:` instead and resolve
at image build; secrets never go through args — they're plain text.)

## 2. Capture the kit + args in `sbxenv.yaml`

Typing flags every time is the old "run these ten commands" problem. `sbxenv.yaml`
is the `compose.yaml` for a sandbox: agent, kits, **and the args each kit needs**,
declared once and checked into the repo:

```bash no-run-button
cat -n sbxenv.yaml
```

### Line by line

| Lines | Part | What it does |
|---|---|---|
| 1 to 2 | `schemaVersion` | This is an environment file, not a kit. Its version is "1". |
| 3 to 4 | `name, agent` | The sandbox name, and the workload name: shell. |
| 5 to 6 | `kits` | The workload, from Docker Hub. |
| 7 to 10 | `source, args` | Your local kit and the values it needs. |
| 11 | `workspace` | Share this folder with the sandbox. |

> **Two version numbers.** A kit file has `schemaVersion: "3"`. An environment file has
> `schemaVersion: "1"`. They are different formats.

Note `agent: shell` — the agent name must match the workload kit (`sbx/shell`).
The `kits:` list mixes a published workload with a **local kit source plus its
args** — the exact thing you just passed on the command line, now recorded.

Preview it — `plan` changes nothing:

```bash no-run-button
sbx env plan
```

Reproduce it with one command — anyone who clones the repo gets the identical box:

```bash no-run-button
sbx env run
```

Approve the workspace when asked. Then, from **Terminal 2**, confirm the file
drove everything:

```bash no-run-button
sbx env exec -- printenv ACME_ENV
```

----

**One kit, many projects, one shareable file.** Last stop: publish your kit so a
whole team can pull it by name. →
