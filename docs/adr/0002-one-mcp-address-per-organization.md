---
status: proposed
---

# One MCP address per organization

A Claude connection works in exactly one organization, so Claude cannot change a price in the wrong shop. Each organization gets its own MCP address, and access tokens are bound to that address, because Claude refuses to add two connectors with the same URL ([open report](https://github.com/anthropics/claude-ai-mcp/issues/178)).

## Considered Options

- **One shared address, organization chosen on the consent page**: a person with two shops could not connect both.
- **One connection for every shop, with a shop argument on each tool**: one wrong argument would change the wrong shop.
