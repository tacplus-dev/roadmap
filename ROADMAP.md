# Platform milestones

- **Multi-cluster, as soon as possible but never blocking 3.0** (Jody 2026-12-02: "We will support multi cluster ASAP. I
  just don't want it to block getting us to the first release."): generated S2S clients to another cluster or
  deployment (tacplus-dev/tacplus#204, approved). redo's second-site copy follows it; redo's local durability is 3.0's.

- **What 3.0 needs first** (the hub's split, Jody may change it): seatrials passing end to end; sign-in and identity
  (tacplus-dev/kernel#26, #2, tacplus-dev/oauth#15, tacplus-dev/gateway#19); the uni-config and configs in kernel
  state (tacplus-dev/operator#17, tacplus-dev/kernel#35, #70, #71); redo, local (tacplus-dev/redo#1); the fleet
  builder (tacplus-dev/tacplus#195, #1038); kernel's Raft traffic on the member port (tacplus-dev/kernel#42, #47,
  tacplus-dev/tacplus#1222); downstream services ported (tacplus-dev/eventbus#3, tacplus-dev/oauth#6,
  tacplus-dev/stratum#5). Everything else approved is built behind these, not ahead of them.
