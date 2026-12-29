# Start from the social-media-management app

Podpilot starts as an adapted copy of the foundation of `merxkit/social-media-management`: TanStack Start on Cloudflare Workers, Drizzle on self-hosted Postgres through Hyperdrive, Better Auth with its organization plugin, and Metronic for the interface. That app already joins these pieces and has invitations, roles, an application shell, tests and local development. Starting empty would repeat that work, and sharing a package would tie the releases of two unrelated products together.

## Consequences

- Posts, channels, publishing and the calendar are not copied.
- The two apps drift apart from the first day. A fix in one is carried to the other by hand.
- What that app calls a tenant is an organization here.
- Podpilot has its own database on the same Postgres server.
- Metronic is private source code that is copied into this repository, so the repository has to be private before the first Metronic file is added.
