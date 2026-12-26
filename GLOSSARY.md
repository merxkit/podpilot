# Podpilot

Podpilot lets a small group of invited people run their Etsy shops from one panel and from Claude, including producing the images they sell on print-on-demand products.

## Language

### Tenancy

**Organization**:
The workspace that owns one Etsy shop's data, members, connections and images. It may exist before its shop is connected.
_Avoid_: Tenant, team, account, workspace

**Shop**:
The Etsy shop that belongs to an organization. An organization has at most one, and a shop belongs to at most one organization.
_Avoid_: Store

### Connections

**Etsy connection**:
The permission a shop's owner gives Podpilot to read and change that shop on Etsy. It can be renewed, but only for the same shop.
_Avoid_: Link, integration

**Claude connection**:
The permission a person gives Claude to act within exactly one organization.
_Avoid_: Connector, grant, session

### Work

**Proposal**:
A prepared change to a listing that has not been sent to Etsy. It is applied at most once and expires if it is not applied.
_Avoid_: Draft, pending edit

**News**:
An event Etsy reported about a shop that is worth telling its people, such as a paid order or a product going out of stock.
_Avoid_: Notification, alert

**Image**:
A generated or print-ready picture that belongs to one organization. Anyone who has its address can open it, but only its organization can work with it.
_Avoid_: Asset, design, file
