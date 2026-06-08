# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python-based MCP (Model Context Protocol) server that acts as a bridge between MCP-compatible clients (like Claude Desktop) and the Google Sheets/Drive APIs. It enables AI assistants to interact with Google Spreadsheets through a defined set of tools.

## Development Commands

```bash
# Install dependencies and run the server locally
uv run mcp-google-sheets

# Run with a specific transport (default: stdio)
uv run mcp-google-sheets --transport sse

# Run with tool filtering (reduce context usage)
uv run mcp-google-sheets --include-tools get_sheet_data,update_cells,list_spreadsheets

# Build the package
uv build

# Build and run Docker image (SSE transport)
docker build -t mcp-google-sheets .
docker run --rm -p 8000:8000 -e HOST=0.0.0.0 -e PORT=8000 -e CREDENTIALS_CONFIG=<base64> mcp-google-sheets
```

## Architecture

The entire server implementation lives in a single file: `src/mcp_google_sheets/server.py`

### Key Components

- **FastMCP Server**: Built on top of `mcp.server.fastmcp.FastMCP` with lifespan management for Google API connections
- **SpreadsheetContext**: Dataclass holding `sheets_service` and `drive_service` API clients, plus optional `folder_id`
- **Authentication Chain**: Checks credentials in this order:
  1. `CREDENTIALS_CONFIG` (Base64-encoded JSON)
  2. `SERVICE_ACCOUNT_PATH` (path to service account JSON)
  3. `CREDENTIALS_PATH`/`TOKEN_PATH` (OAuth 2.0 flow)
  4. Application Default Credentials (ADC)

### Tool Registration Pattern

The codebase uses a custom `@tool()` decorator wrapper (lines 178-206) that conditionally registers tools based on `ENABLED_TOOLS`. This allows runtime filtering via `--include-tools` CLI arg or `ENABLED_TOOLS` env var.

```python
@tool(annotations=ToolAnnotations(title="...", readOnlyHint=True))
def tool_name(..., ctx: Context = None):
    sheets_service = ctx.request_context.lifespan_context.sheets_service
    # ... implementation
```

### Available Tools (24 total)

Read-only: `get_sheet_data`, `get_sheet_formulas`, `list_sheets`, `list_spreadsheets`, `list_folders`, `get_multiple_sheet_data`, `get_multiple_spreadsheet_summary`, `search_spreadsheets`, `find_in_spreadsheet`

Write/Destructive: `update_cells`, `batch_update_cells`, `add_rows`, `add_columns`, `create_spreadsheet`, `create_sheet`, `copy_sheet`, `rename_sheet`, `share_spreadsheet`, `batch_update`, `format_cells`, `set_dimensions`, `merge_cells`, `set_borders`, `add_all_borders`

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `SERVICE_ACCOUNT_PATH` | Path to service account JSON key |
| `DRIVE_FOLDER_ID` | Default Google Drive folder ID for operations |
| `CREDENTIALS_PATH` | Path to OAuth 2.0 client ID JSON (default: `credentials.json`) |
| `TOKEN_PATH` | Path to store OAuth token (default: `token.json`) |
| `CREDENTIALS_CONFIG` | Base64-encoded credentials JSON content |
| `ENABLED_TOOLS` | Comma-separated list of tool names to enable |
| `HOST`/`FASTMCP_HOST` | Server host for SSE transport (default: `0.0.0.0`) |
| `PORT`/`FASTMCP_PORT` | Server port for SSE transport (default: `8000`) |

## ID Reference

```
Spreadsheet ID: https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit
Folder ID: https://drive.google.com/drive/folders/{FOLDER_ID}
```
