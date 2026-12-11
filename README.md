# staynodes

Vacation rental search and availability, plus rental-node protocol verification. staynodes is a local forwarding client for the hosted MCP service at www.hemmabo.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`hemmabo_search_properties`** — Search available vacation rental properties by location and travel dates. Required: `guests`, `checkIn`, `checkOut`.
- **`hemmabo_check_availability`** — Use this tool to answer "is it free these dates?" for one known propertyId — a yes/no with conflict details, no signed price. Required: `propertyId`, `checkIn`, `checkOut`.
- **`vrp_verify_node`** — Verify that a vacation-rental host domain is a valid Vacation Rental Protocol (VRP) node before trusting it. Required: `domain`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/staynodes mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "staynodes": {
      "command": "npx",
      "args": ["-y", "@reneturcios/staynodes", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/staynodes
docker run --rm ghcr.io/cloudcorprecords/staynodes hemmabo_search_properties '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
staynodes hemmabo_search_properties '{"guests":1,"checkIn":"test checkIn","checkOut":"test checkOut"}'
staynodes hemmabo_check_availability '{"propertyId":"test propertyId","checkIn":"test checkIn","checkOut":"test checkOut"}'
staynodes --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.hemmabo.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so staynodes sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `staynodes error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 3 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
