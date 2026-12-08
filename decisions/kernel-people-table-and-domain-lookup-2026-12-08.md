# kernel#2 people table spelling and panel; oauth#15 domain lookup (2026-12-08)

Jody, 2026-12-07 21:4x MST, to the hub's three questions: "Almost certainly whatever you recommend." The hub's recommendations, now decided:

1. **kernel#2, panel review on "identity graph in kernel": waived.** The design was decided on 2026-10-28 (items/flock-design-2026-10-28.md, "Decided: the identity graph stays in kernel"); a panel now would cost days of the release week.
2. **kernel#2, spelling of the root: `label: ["flock"]`.** It is what the tacplus generator ships (tacplus#206: generated merge, unique check, deletion marks for a root labelled flock). `scope: FLEET` stays an unbuilt follow-up in tacplus and is not waited for.
3. **oauth#15, AuthorizeSignInDomain: accepted as is.** Anyone can learn whether a domain is registered by calling the lookup, within the existing rate limits. Sign-in discovery by domain reveals this by design; no stronger limit for now.

Note on 3, added the same evening after Jody asked "I don't think we lookup the domain. We use TXT dns records": the hub had not read the sign-in plan before recommending. Read since: items/login-flow-design-2026-10-29.md has both. DNS TXT proves ownership when a tenant **registers** a domain (and is rechecked periodically); at **sign-in** the Custom choice looks the typed domain up in our records, "no discovery and no ad-hoc sign-in (Jody)". oauth#15 implements that sign-in lookup. Item 3 was held until Jody confirmed; he did the same evening and added the TXT rule for own IdPs: decisions/own-idp-by-dns-txt-2026-12-08.md. Item 3 stands.

Reversible: each can be reopened by Jody on its issue.
