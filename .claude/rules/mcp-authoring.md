# MCP Authoring — how to write tools in this server

Guidance for changing `server.py` as an MCP server, current to spec revision
**2026-07-28** and the `mcp` package (v2 `MCPServer`) this project uses. Read
`architecture.md` for the component map; this file is about MCP conventions.

## SDK and versions

- This server uses the **v2 `MCPServer` API in the official `mcp` package**:
  `from mcp.server.mcpserver import Context, MCPServer`. It was migrated off the
  v1 FastMCP API (`mcp.server.fastmcp`, removed in `mcp` 2.x).
- **`mcp` is pinned `>=2`** in `requirements.txt` and `pyproject.toml`. Don't
  downgrade without reverting the migration. Currently resolves to `mcp` 2.3.
- v1→v2 gotchas that bit this migration, in case of future SDK moves:
  - `Context` is generic `Context[LifespanContextT, RequestT]` — the type-param
    order flipped from v1's `Context[SessionT, LifespanContextT]`. Here that's
    `Context[AppContext, Any]`.
  - `ctx.request_context.lifespan_context` is **unchanged** — still how a tool
    reaches `AppContext`. (`ctx.fastmcp` → `ctx.mcp_server` if you ever need it.)
  - `ctx` is still injected when typed `Context[...] | None = None`; it does not
    leak into the input schema. The `@tool()` wrapper's `functools.wraps` keeps
    this working.
  - `mcp.run()` still defaults to stdio; transport kwargs moved from the
    constructor to `run()`.
  - On the wire, results carry `isError`, but the v2 Python `CallToolResult`
    object exposes it as `is_error` (snake_case) — matters only in test harness
    code, not in tools.
- Single registration path: `~/.claude/mcp.json` → project `.venv/bin/python`.
  There is no second definition anymore (a duplicate pyenv one was removed).

## Tool design

- **One tool, one responsibility; keep reads separate from writes.** No
  do-everything tool with a dozen switches.
- **Tool count is a cost.** Past ~20 tools per server, model tool-selection
  accuracy drops. This server is already well over that (project / UI / OCR /
  verification / SSH / calibration). That's a deliberate tradeoff carried by the
  layered `automation-playbook.md` — don't add tools casually; prefer extending
  an existing one or adding a parameter with a safe default.
- **MCP tool signatures are public API.** Renaming a parameter or changing its
  type is a breaking change. Add new params with defaults; don't repurpose old
  ones.
- **The docstring is written for the model, not the developer.** First 1–2
  sentences say when to call the tool. Document each parameter's format and
  units (`"[x, y, width, height] in screenshot-space"`, not `"region"`).
- **`inputSchema` must be valid JSON Schema, never null.** FastMCP builds it from
  the signature + type hints, so keep every parameter annotated. A decorator
  that wraps a tool must use `functools.wraps` or FastMCP will read the wrong
  signature and emit a broken schema.

## Errors as results (enforced centrally)

The 2026-07-28 contract: validation and runtime failures come back as tool
*results* the model can read, not as exceptions that cross the boundary as an
opaque error.

- **Register tools with `@tool()`, not `@mcp.tool()`.** `tool()` (defined right
  after the `mcp` instance) is a drop-in wrapper that catches any exception,
  logs it with `_log_error`, and returns `"Error in <tool>: <msg>"`. This gives
  one place for the "errors as results" contract and keeps the *all tool calls
  logged* guarantee (`project_read_logs(level_filter="ERROR")`) — raising past
  the boundary would skip the project log.
- The boundary must **never raise** — its own logging call is itself wrapped in
  try/except. Don't add anything after the `return` that can throw.
- Tools may still do their own `try/except` for a *better* message (see
  `ssh_execute` surfacing stdout/stderr/exit code). The outer boundary is the
  safety net, not a replacement for a good in-tool message.
- Inside a tool, raising `ValueError("No project initialized…")` is fine — the
  boundary turns it into a clean result. Reserve richer handling for cases where
  a generic message would leave the model stuck.

## Statelessness

The spec now says a server MUST NOT rely on earlier requests on the same
connection; cross-call state should travel as opaque handles passed back as tool
arguments. This server keeps `project`, `last_zoom`, and the live SSH connection
in `AppContext` across calls. That is **fine for a local single-client stdio
server** and is how it works today. It is the one thing that would need rework
before exposing this over Streamable HTTP — don't add more hidden cross-call
state without a reason.

## Transport and credentials

- **stdio** is the transport here (local tool, one client). Don't switch to
  Streamable HTTP without the spec's HTTP requirements: bind `127.0.0.1`,
  validate `Origin`, enforce `MCP-Protocol-Version`, implement `server/discover`.
- **Credentials live in the server env** (`VM_HOST`, `VM_USER`, `VM_IDENTITY`,
  …), never in a prompt or a tool argument. Keep it that way. See `security.md`.

## Startup must not require the VM

`LazySSH` lets the server start when the VM is powered off and connects on the
first SSH-touching call. Consequences to respect:

- Any tool that reaches the VM can now fail at *connect* time, not just mid-op.
  The `@tool()` boundary is what turns that into a readable result — this is why
  every tool goes through it.
- Display calibration is deferred to first connect (1:1 placeholder until then).
  Don't move probing back into `lifespan`.

## Before committing a tool change

- `uvx ruff check server.py`
- `uv run --with pytest --with Pillow --with asyncssh pytest test_ssh_tools.py`
- Import-and-list check (catches schema/decorator breakage without a VM):
  `./.venv/bin/python -c "import asyncio, server; print(len(asyncio.run(server.mcp.list_tools())))"`
