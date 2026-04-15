# Learning Notes: MCP Client + Server Project

## Project Overview

I built a CLI document assistant with two parts:
- an MCP client for user interaction
- a custom MCP server for document operations

Documents are stored in memory, and the client/server communicate through MCP.

## What I Implemented

- **Tools**
  - `read_doc_contents(doc_id)` for reading document text
  - `edit_document(doc_id, old_str, new_str)` for updating document text
  - Added validation and clear errors for invalid `doc_id`

- **Resources**
  - `docs://documents` to list all document IDs
  - `docs://documents/{doc_id}` to fetch one document
  - Used by CLI autocomplete and `@document` references

- **Prompts**
  - Added a formatting prompt (`/format`) on server side
  - Implemented prompt retrieval and usage on client side

- **Client Core Methods**
  - session connect/initialize
  - list/call tools
  - list/get prompts
  - read resources

## Architecture Understanding

- `main.py` runs the app and wires components.
- `mcp_client.py` is the MCP protocol caller.
- `mcp_server.py` exposes tools/resources/prompts.
- `core/cli.py` and `core/cli_chat.py` handle UX and command flow.

Flow:
1. User enters CLI input.
2. Client decides question vs command vs `@resource`.
3. Client calls MCP endpoints.
4. Server returns document or prompt results.

## Testing Practice

- `uv run mcp_server.py` to verify server startup
- `uv run main.py` for end-to-end CLI behavior
- Used MCP inspector/dev mode to validate tool and prompt contracts

## Key Lessons

- Environment consistency is critical (`uv run ...`, correct virtualenv).
- Version compatibility matters (Python and dependency API changes).
- Official docs can differ by package version; verify locally before copying.
- Return contracts matter: one `None` in client methods can break completion/UX.

## Reusable Checklist

1. Build minimal tools first and test them.
2. Add resources for discoverability and referencing.
3. Add prompts for command workflows.
4. Implement and test client methods one by one.
5. Validate server contracts with inspector before full integration.
