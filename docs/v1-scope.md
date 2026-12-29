# V1 scope

V1 does what the two Workers in `ArtisanXL/mcp-workers` do today, for several organizations, in one app. Terms are defined in the [glossary](../GLOSSARY.md).

## People and access

- Operators open organizations and invite the first owner. There is no open sign-up and no billing.
- A person can belong to several organizations and switch between them.

| Capability | Owner | Admin | Member |
| --- | --- | --- | --- |
| See orders, products, the payment account and news | Yes | Yes | Yes |
| Prepare, apply and reject proposals | Yes | Yes | Yes |
| Generate images and prepare them for print | Yes | Yes | Yes |
| Manage the Etsy app and the Etsy connection | Yes | Yes | No |
| Invite and manage people | Yes | Yes | No |

## What it does

| Capability | In the panel | Through Claude |
| --- | --- | --- |
| Shop summary | Yes | Yes |
| Orders, read only | Yes | Yes, without the buyer's name and address |
| Products: price, stock, title, description and tags | Yes | Yes |
| Publish and unpublish an existing product | Yes | No |
| Payment account, read only | Yes | Yes |
| News | Yes | Yes |
| Generate images and prepare them for print | Yes | Yes |

- Every change to a listing is a proposal first. Before it is applied, the current value is read from Etsy again, and nothing is sent when it has changed since.
- Proposals that Claude prepared also appear in the panel, where they can be applied or rejected.
- News is shown in the panel to everyone in the organization. An organization can also connect its own Claude routine, which Podpilot starts when there is news.
- An operator sets each organization's daily image limit. Together they stay within 10,000 neurons a day, Cloudflare's free allocation. Paid models stay off.
- The interface is in Turkish and English. Turkish text lives only in translation files.

## Moving from the two Workers

- Pawplane becomes the first organization and connects to Etsy again. Nothing stored in the old Workers is moved.
- The old Workers are closed only after Podpilot works with the real shop and the project owner agrees.
- Addresses of existing images keep working.

## Not in V1

Printify, deleting products, publishing drafts, renewing listings, writing to orders, emails about news, open sign-up and billing.
