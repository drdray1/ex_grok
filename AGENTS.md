# ExGrok

Elixir client for the [xAI Grok API](https://docs.x.ai/).

Covers chat completions, the agentic Responses API (server-side + MCP tools,
structured output), and the rest of the xAI surface documented in the README.
Uses Req + Jason, plus a websocket/mint piece where streaming needs it.

This is a published client used by other Drayton apps (recipez Instagram
generator, scribe transcription, etc.). Keep the public API stable.


## Conventions

- HTTP with `Req`, JSON with `Jason`. Return `{:ok, value}` or `{:error, reason}`.
- Tests must not hit the network: use `Req.Test` or `Mimic` stubs already in the suite.
- Do not add dependencies unless asked. Keep the public API stable.
- Run `mix test` and `mix format --check-formatted` before committing.

