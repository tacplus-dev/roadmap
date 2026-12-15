# Platform roadmap

## 3.0

[Ship tac.plus 3.0](https://github.com/tacplus-dev/roadmap/issues/7) when Doppelganger can run end to end on the platform. The release covers sign-in, identity, tenant isolation, fleet assembly, durable local state and end-to-end acceptance. The Java kernel ships with 3.0.

## 3.1

[Ship tac.plus 3.1](https://github.com/tacplus-dev/roadmap/issues/9) with a customer journey that links multiple sign-in providers to one XID, isolates personal preferences and supports company onboarding. The platform stays independent of any customer's business model.

## Independent goals

- [Run a fleet locally in one container](https://github.com/tacplus-dev/roadmap/issues/8) with a process for each service.
- [Develop the Rust kernel](https://github.com/tacplus-dev/kernel/issues/90) in parallel. Switch when it satisfies the same contracts.
- [Support cross-cluster routing](https://github.com/tacplus-dev/tacplus/issues/204) without delaying 3.0.
- [Support downstream signup approval with generated reverse RPCs](decisions/reverse-rpc-signup-2026-12-15.md) after 3.0.
