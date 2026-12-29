---
status: accepted
---

# One MCP address per organization

A Claude connection works in exactly one organization, so Claude cannot change a price in the wrong shop. Each organization gets its own MCP address, and access tokens are bound to that address, because Claude refuses to add two connectors with the same URL ([open report](https://github.com/anthropics/claude-ai-mcp/issues/178)).

## Considered Options

- **One shared address, organization chosen on the consent page**: a person with two shops could not connect both.
- **One connection for every shop, with a shop argument on each tool**: one wrong argument would change the wrong shop.

## Consequences

- Each organization is a resource of its own in Better Auth's OAuth provider, which can add resources at runtime and binds a token to the resource it was requested for. The app this one starts from registers a single fixed resource, so that part is changed.
- The organization in the address must be the one the token is bound to, and the person must still be a member of it at every call.
- An organization's address cannot change once it exists, because Claude connections would break.
