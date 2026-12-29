# Each organization brings its own Etsy app

Every organization registers its own Etsy app and enters its keys in Podpilot, instead of all shops connecting through one app of ours. Etsy approves a Seller App within minutes but lets it reach only its owner's shop. One app for several shops needs Commercial Access, which is reviewed by hand and requires an approved Personal App, and [Etsy no longer lets developers create those](https://developers.etsy.com/documentation/).

## Consequences

- Connecting a shop takes more steps: the owner creates the app at Etsy and copies its keys and webhook secret, so the panel has to guide them.
- Keys are stored encrypted per organization, not as secrets of the Worker.
- Etsy's rate limits apply per app, so one busy shop does not slow down another.
- A seller can have only one active app. A shop that already has one uses that app and adds Podpilot's callback address to it.
