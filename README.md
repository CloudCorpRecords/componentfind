# componentfind

Searchable Vue component registry: docs, examples and add commands for storefronts, rebuilt. componentfind is a local forwarding client for the hosted MCP service at mcp.ui.frontic.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_registry_items`** — Search Frontic UI items by name and description.
- **`get_item_docs`** — Return the docs of Frontic UI items: install command, examples, how the parts nest, every part's props, events and slots, what else the item exports, styling, source, and the API of the items its example uses. Required: `items`.
- **`get_item_examples`** — Return a Frontic UI item's examples as source, the main one first. Required: `name`.
- **`get_add_command`** — Return the CLI command that adds Frontic UI items to a project. Required: `items`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/componentfind mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "componentfind": {
      "command": "npx",
      "args": ["-y", "@reneturcios/componentfind", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/componentfind
docker run --rm ghcr.io/cloudcorprecords/componentfind search_registry_items '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
componentfind search_registry_items '{}'
componentfind get_item_docs '{"items":["a","b"]}'
componentfind --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `COMPONENTFIND_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.ui.frontic.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so componentfind sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `componentfind error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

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
