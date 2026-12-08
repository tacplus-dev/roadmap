# A company's own IdP is named by a DNS TXT record (2026-12-08)

Amends items/login-flow-design-2026-10-29.md ("Registered domains"). Jody, 2026-12-07 evening MST: "Most customers will use Google or Microsoft. For those who use their own IDP they should add a TXT entry for a fixed tacplus entry which tells us what their IDP is." Asked when the record is read, he chose: at registration, then re-checked ("Yes that works").

## Decided
- **Google and Microsoft customers** use those buttons; they need no record for the IdP.
- **A company with its own OIDC IdP** adds one TXT record at a fixed name under its domain, `_tacplus.<domain>`, that names the IdP's issuer. The same record is the proof that the company controls the domain: registering the domain and naming the IdP are one step.
- **It is read when the domain is registered and on the periodic re-check, not at sign-in.** Sign-in's Custom choice still looks the typed domain up in our records only (oauth#15, as merged): "no discovery and no ad-hoc sign-in" stands.
- **A changed issuer in the record is never followed on its own.** The re-check reports it and the tenant's admin confirms it; until then sign-in keeps the stored issuer. A missing record follows the existing lapse rule. Reason: otherwise whoever takes over the DNS can sign in as anyone of that company.
- The earlier question on oauth#15 (a registered domain can be looked up within the rate limits) is settled: accepted; the record is public DNS anyway.

## The hub's picks (Jody: "almost certainly whatever you recommend"; reopen on the issue)
- Record text: `v=TAC1;iss=<https issuer URL>`, the shape of the `_openid` record oauth already parses (src/signin_email.rs).
- The client id and secret stay where they are today, in the tenant's config (OAuthTenantConfig.signin); DNS carries no secret.
- `ClassifySignInEmail` (email → `_openid` TXT / WebFinger / MX, older than the 10-29 design, which rules out asking for an email and discovery) is not part of sign-in; removing it is its own issue.
