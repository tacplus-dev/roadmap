# Workloads outside the cluster get short-lived kernel tokens by their cloud identity (DECIDED 2026-11-28)

Jody, 2026-11-28 ("yes do all of this", on the hub's recommendation in roadmap#4).

**Context.** Workloads outside a Kubernetes cluster need tokens for the services they call. The first are the per-project
looper VMs (`looper-build-vms-2026-11-24.md`), and the model is the first service. Today each VM reads a static secret
(Secret Manager `tacplus-ci/looper-model-token`, copied from the looper project's `CLAUDE_CODE_OAUTH_TOKEN`), so every VM
holds a long-lived vendor credential. Jody asked for the cluster to issue tokens to VMs by their cloud identity instead
(roadmap#4, 2026-11-24).

**Decision.**
- **The issuer is the cluster's kernel.** No new issuer is added: kernel already mints workload tokens and runs the deny
  list.
- **A VM proves itself with its GCE instance identity token.** The VM gets it from the metadata server, with `format=full`
  and the kernel as audience. Kernel verifies Google's signature, the audience and the token's age. It accepts the VM
  only if its project and service account are on an allow-list, and maps it to a workload identity. A token from any
  other project or account is refused.
- **Kernel tokens live 1 hour.** The VM refreshes them before they expire by presenting a fresh instance identity token.
  There is no refresh token and no stored credential.
- **The model vendor's credential stays inside llmproxy.** The VM calls the model through llmproxy with its kernel
  token, and only llmproxy holds the vendor's key or federation. The static `looper-model-token` is removed once this
  works.
- **Revocation uses kernel's deny list,** as for every other workload token. Taking an account off the allow-list stops
  any new tokens being issued to it.

**Consequences.**
- No VM holds a long-lived credential. A VM that is copied or leaks has at most an hour of access, and only as itself.
- Other clouds follow the same pattern with their own instance identity documents: Azure managed identity tokens, AWS
  signed instance identity. Each is added only when it is needed. Non-VM workloads outside the cluster use the same path
  with their platform's identity token.
- The allow-list belongs to the deployment's configuration. It names the projects and service accounts that cloud's
  pipeline creates, so it follows those changes through the pipeline and is never edited by hand.
- Until the looper side lands, the static secret stays (`tp-followup-oauth-outside-k8s`).

**Issues.**
- tacplus-dev/kernel#80: accept a GCE instance identity token from an allow-listed project and service
  account; mint a 1-hour workload token; the deny list applies.
- tacplus-dev/looper#283: looper VMs fetch and refresh that token and call the model through llmproxy; the
  static `looper-model-token` is removed. Blocked by the kernel issue.

## Correction (Jody, 2026-11-29)

**Loopers can't use llmproxy.** The model half of this decision ("the model vendor's credential stays inside llmproxy";
looper VMs call the model through llmproxy) is withdrawn. It came from the hub's recommendation, which carried the
fleet's model rule over to the loopers, and Jody approved it as part of a batch. The looper VMs keep their own model
token (`tacplus-ci/looper-model-token`). tacplus-dev/looper#283 and tacplus-dev/fleet-seatrials#89 are closed as not
planned. tacplus-dev/kernel#80 (kernel accepts a GCE instance identity token for a 1 h workload token) has landed, but
nothing configures it: no allow-list, no route, no caller.
