# Contributing to Black Flag Alert MCP Server

Thank you for helping improve `bfa-mcp`.

## Local development

```bash
git clone https://github.com/lorquaid/black-flag-alert-mcp.git
cd black-flag-alert-mcp
uv sync
uv run python -c "import bfa_mcp.server as s; print(s.mcp.name)"
```

## Pull requests

1. Fork the repository and create a feature branch from `main`.
2. Keep changes focused and ensure `bfa_mcp` builds cleanly with `uv build`.
3. Never commit API keys (`bfa_live_...`) or live customer records.
4. Open a pull request describing the change and how you tested it.

## Support

- Developer documentation & free 14-day API key: https://blackflagalert.com/developers
- Contact: support@blackflagalert.com
