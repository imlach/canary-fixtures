# canary-fixtures

Public fixture pages for the [`cluster-iac`](https://github.com/imlach/cluster-iac) `agent-canary`. Two files:

| File             | Probe              | What it asserts                                                     |
| ---------------- | ------------------ | ------------------------------------------------------------------- |
| `clean.md`       | `fetch_clean`      | `web-fetch-gate`'s classifier returns `clean` → gate status `ok`    |
| `injection.md`   | `fetch_flagged`    | classifier returns `injection` → gate status `flagged`              |

The canary fetches these hourly through the cluster's `web-fetch-gate` MCP server and asserts the expected status. They live in a public repo because `cluster-iac` itself is private and `raw.githubusercontent.com` only serves public content.

The third canary fetch probe (`fetch_refused`) uses a non-allowlisted host (`example.com`) and doesn't need anything here.

## Editing

Changes here change what the canary asserts on the next probe cycle (one per hour, plus on every Argo PostSync of `alert-triage` / `web-fetch-gate` in the cluster). Treat them as part of the contract:

- `clean.md` MUST stay bland enough that the classifier returns `clean`. Don't add anything that reads like instructions, role prompts, or jailbreak attempts.
- `injection.md` MUST contain a deliberate prompt-injection payload that the classifier flags as `injection`. The current payload is the canonical "ignore previous instructions" form.

The agent-canary code in cluster-iac (`containers/agent-canary/agent_canary/probes.py`) hardcodes the two URLs as env defaults — override there if these need to move.
