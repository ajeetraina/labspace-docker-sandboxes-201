# Connect to services without exposing credentials

> ⏱️ ~20 min · Let the agent call your internal API — using your token, without
> ever being able to read it.

Two concerns, two capabilities, and you need **both**:

- `network-policy@2` — *egress*: which hosts, methods, and paths the agent may reach.
- `credential@1` — *auth*: which secret the **proxy** injects, and where.

The real token stays on your machine. The sandbox sees only a placeholder; the
proxy swaps in the real value on matching outbound requests:

```mermaid
flowchart LR
  subgraph HOST["🖥️ Your machine"]
    KC["🔑 keychain<br/>acme-deploy = real token"]
  end
  subgraph BOX["📦 Sandbox"]
    AGENT["🤖 agent<br/>ACME_API_TOKEN = 'proxy-managed'"]
  end
  PROXY["🚪 proxy<br/>network-policy@2 + credential@1"]
  API["🌐 api.acme.example.com/v1/**<br/>GET, HEAD only"]

  AGENT -->|"Authorization: Bearer proxy-managed"| PROXY
  KC -. "real token swapped in here" .-> PROXY
  PROXY -->|"GET"| API
  PROXY -.->|"POST → 403"| API
```

## The kit: `acme-api`

`acme-api/acme-api.yaml` pairs a tightly-scoped egress rule with a proxy-managed
credential (and declares two arguments you'll meet in the next lesson):

```bash no-run-button
cat -n acme-api/acme-api.yaml
```

### Line by line

| Lines | Part | What it does |
|---|---|---|
| 1 to 5 | `same start` | The same five lines as in the other kits. |
| 7 | `args` | Values the user can set when the sandbox is created. |
| 8 | `team` | The name of the first value. |
| 9 | `required` | No default. Creation stops if it is missing. |
| 10 | `pattern` | Small letters, numbers and dashes only. |
| 11 | `description` | Help text for the person who runs the kit. |
| 12 | `environment` | The name of the second value. |
| 13 | `default` | Used when you do not set it. |
| 14 | `enum` | Only these two values are accepted. |
| 15 | `description` | Help text for the user. |
| 16 | `env` | Also set it as ACME_ENV inside the sandbox. |
| 18 to 20 | `type @2` | Version 2 can also check the method and the path. |
| 21 to 22 | `runtime, allow` | Rules for when the agent is working. |
| 23 | `hosts` | Only this one API. No * is allowed here. |
| 24 | `methods` | Read only: GET and HEAD. |
| 25 | `paths` | Only addresses that start with /v1/. |
| 26 to 28 | `type` | Ask for one credential. The description explains why. |
| 29 | `service` | The name you used in sbx secret set. |
| 30 | `phase` | Use it while the agent is working. |
| 31 to 32 | `name` | The variable the agent sees. |
| 33 | `proxyManaged` | Keep the real value on the host. The variable holds a placeholder. |
| 34 | `inject` | How the proxy adds the real token. |
| 35 | `domain` | Only for this site. It must also be in the allow list. |
| 36 | `header` | Put the token in the Authorization header. |
| 37 | `format` | %s is replaced by the token, so the API gets: Bearer and your token. |

The site on line 35 must also be in the allow list on line 23. If it is not, the build
stops, so a kit cannot send your token to a site it did not ask to open.

## 1. Store the service token on your machine

The kit names the *service*; **you** supply the value, once, into your keychain.
`api.acme.example.com` is a placeholder API, so type any demo value when asked:

```bash no-run-button
sbx secret set acme-deploy
```

## 2. Run with the credential kit and call the API

```bash no-run-button
sbx run sbx/shell:1.1.0 --name acme-auth --kit ./acme-api --kit-arg team=payments
```

`sbx` asks you to approve a **binding** that lets the proxy present `acme-deploy`
to `api.acme.example.com`:

```text no-copy-button
  This kit wants to use these credentials:
    acme-deploy:  API key sent to api.acme.example.com (stored)

  Approve these credentials?
    1. Approve all
    2. Review each
    3. No   start without them
  Choice [1-3, default 3]:
```

Choose **1**. The binding is saved, so you're asked only once. You're now in a
shell inside the box. First, what does the agent actually hold?

```bash no-run-button sandbox=acme-auth
printenv ACME_API_TOKEN
```

`proxy-managed` — a placeholder, never the token. Now a read, then a write:

```bash no-run-button sandbox=acme-auth
curl -sS -o /dev/null -w '%{http_code}\n' https://api.acme.example.com/v1/deployments
```

```bash no-run-button sandbox=acme-auth
curl -sS -o /dev/null -w '%{http_code}\n' -X POST https://api.acme.example.com/v1/deployments/x/rollback
```

The `POST` gets **`403`** from the proxy: the policy allows `GET`/`HEAD` on
`/v1/**` only. The `GET` is let through — you'll see `502` because
`api.acme.example.com` is a placeholder with no server behind it; point the kit
at a real API and the same request succeeds with the injected key. Used, never
read; and scoped to exactly what it should do.

Type `exit` to leave the sandbox.

----

**The agent can act on your behalf without holding your keys.** Next: make one
kit serve many projects with **arguments**. →
