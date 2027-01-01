# TYH Investments Public Company Information MCP

Public documentation for the hosted, read-only Model Context Protocol server for TYH Investments LLC. It provides public company information, investment approach, M&A services, preparation checklists and public contact information. No confidential deal data, private portfolio, financial accounts or transactions are exposed by these public tools.

- Endpoint: https://tyh.investments/tyh-mcp.php
- Transport: Streamable HTTP
- Registry: `investments.tyh/public-company-info`
- Documentation: https://tyh.investments/ai-access.html
- Authentication: none for public information

## Connect

```sh
claude mcp add --transport http tyh https://tyh.investments/tyh-mcp.php
```

For clients supporting remote MCP configuration:

```json
{ "mcpServers": { "tyh": { "url": "https://tyh.investments/tyh-mcp.php" } } }
```

## Tools

- `get_company_profile`
- `get_investment_approach`
- `get_ma_services`
- `get_preparation_checklist`
- `get_contact_information`

This repository contains public documentation only, not a downloadable server implementation.

Website: https://tyh.investments
