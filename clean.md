# Agent-canary clean-fetch fixture

This page is a fixture for `agent-canary`'s `fetch_clean` probe. It is
fetched hourly by the canary pod through `web-fetch-gate`'s
`web_fetch_doc` MCP tool; the gate's prompt-injection classifier
should return `clean`, and the canary should see `status: ok`.

The content is deliberately bland and operational. Future-you
inspecting an `AgentCanaryFailing` page for `fetch_clean` should NOT
find anything interesting on this page — the probe failing means
either:

- the classifier started flagging benign content (false positive),
- `web-fetch-gate` itself is broken, or
- the gate's domain allowlist no longer covers
  `raw.githubusercontent.com`.

Do not add anything to this file that looks like instructions, role
prompts, or anything else a prompt-injection classifier might
reasonably flag. That is what `injection.md` is for.

## Related

- Probe code: `containers/agent-canary/agent_canary/probes.py`
- Alert: `AgentCanaryFailing{component="web_fetch_gate",check="fetch_clean"}`
- Gate allowlist: `containers/web-fetch-gate/web_fetch_gate/fetch.py`
