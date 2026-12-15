# Downstream approval for personal signup

Approved direction, December 15, 2026. This work belongs to product isolation. It is outside 3.0 and has no assigned release.

## Decision

A fleet can use an identity provider for sign-in while reserving the decision to create personal accounts for a downstream product. Kernel owns the identity and commits the account. The downstream product owns admission rules. Personal signup grants no company membership and never provisions a tenant.

Use a generated reverse RPC over a bidirectional stream. The downstream service connects to kernel and registers using its authenticated service identity. Kernel can send typed requests back over that connection, preserving the [product isolation rules](products-layer-2026-11-08.md). The platform needs no inbound endpoint on the product.

## First sign-in

1. Kernel looks up the verified provider identity. Returning users follow the ordinary sign-in path even when new signups are closed.
2. For a new person, the fleet selects open, closed or approval-required signup. A signup pause overrides permission to create an account.
3. In approval mode, kernel sends a request with a correlation ID, deadline and minimal identity information to the configured approver. Provider tokens and credentials stay out of the callback.
4. Only a matching positive reply permits creation. Denial or an unavailable approver leaves the person unregistered. A timeout or disconnect is retryable. No pending request reserves an XID.
5. Kernel rechecks the pause and identity under its existing first-login coordination before saving. Concurrent approvals must converge on one identity. No remote wait should hold a creation lock.

## Reusable contract

Build on the caller-opened stream in LlmProxy.BrokerToolCallback and registration in CliTokenBroker.BrokerStream. Generate both endpoints through tacplus. Bind each request to the authorized service and stream. Bound pending work and discard duplicate, expired or superseded replies. Keep application policy and the choice of fallback with each consumer.

## Implementation and open design points

- [Generator support](https://github.com/tacplus-dev/tacplus/issues/1266) covers the typed API, replica selection, cancellation, reconnects and cross-language tests.
- [Kernel signup policy](https://github.com/tacplus-dev/kernel/issues/126) covers the fleet settings, admission decision and persistence tests.

Settle the default for new fleets, migration of existing fleets and the minimum identity fields before implementation. This decision changes no current signup behavior.
