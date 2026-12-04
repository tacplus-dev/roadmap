# Limit what identity a third party sees: claims per tenant, and pseudonymous principals

- **Status:** held
- **Owner:** Jody
- **Opened:** 2026-12-04
- **Held on:** Jody's go. A follow-up note for later, not a feature yet: no issue, no ROADMAP line, nothing to build.
- **Gets more expensive while held:** every new integration that sends a token or identity outside (an LLM vendor
  first) adds another place to change later. It is a security matter: review it before production.
- **Records:** this note.

## What

Jody, 2026-12-04: "currently we might be leaking information to 3rd parties via OIDC. We should limit the claims that
go to a third party like the LLM. This should be a configuration of some sort at a per tenant level. We might also
want to introduce something like the ability to send pseudo random principals that we can map back to the user but
the LLM does not know that a request comes from a given user."

Two parts:

1. **Claims that leave are limited, per tenant.** When a token or identity goes to a party outside the deployment (an
   LLM vendor, another cloud), only the claims that tenant's configuration allows go with it. The default is the
   least that works.
2. **Pseudonymous principals.** The outside party may be given a pseudo-random principal in place of the user's. The
   platform can map it back to the user; the outside party cannot tell which user a request is from, or that two
   requests are from the same one unless we choose that.

## Why held / why now

Not verified yet: what actually leaves today. "Might be leaking" is the state of knowledge. Nothing is built on this
note until that is looked at.

## Minimal path

Not designed. First step when taken up, before any design: **an inventory of what leaves today**: for each place the
platform presents a token or identity to an outside party (llmproxy to the model vendors; the external workload
identity of tacplus-dev/kernel#27, where deployments act as OIDC issuers that GCP, Azure and AWS trust; anything
else), which claims are in it, and which of them name a user or a tenant.

Open for the design: where the per-tenant setting lives (the tenant's config in kernel state is the obvious place);
whether the pseudonym is stable per user, per session or per request, and per third party (a pairwise identifier, as
the sign-in design already uses for tenant mappings: tacplus-dev/kernel#26); who may map it back and how that is
audited; what the vendor's own abuse and rate controls need from us.
