# FILOPOW Core 5.3.0

**Mandatory upgrade.** 5.3.0 schedules a network upgrade (hard fork) at **block 260000**
(about 8 January 2027 at one block per minute). Nodes, pools, exchanges and smartnodes that are
still on an older version when block 260000 is reached will stop following the network.

## What activates at block 260000

- **IPv6 smartnodes.** `protx register*` and `protx update_service` accept an IPv6 service
  address (`[2001:db8::1]:7767`). Before the fork only IPv4 is valid. See
  [smartnodes.md](smartnodes.md#ipv6-smartnodes).
- **Asset layer** (assets, messaging, restricted assets). 5.2.0 scheduled it for block 50000, but
  the miners and most nodes stayed on 5.1.3, so it never activated on the main chain. It moves to
  the same fork height. Until block 260000, 5.3.0 validates exactly like 5.1.3.
  **5.2.0 users must upgrade as well**: do not create asset transactions on 5.2.0, the network
  rejects them until block 260000.

## Other changes

- Smartnode IPv6 is now a fixed consensus height instead of `SPORK_22_ENABLE_IPV6`; the spork is
  deprecated and has no effect.
- Smartnodes detect their IPv6 address, and on dual-stack hosts use the registered address
  (IPv4 or IPv6) when it is one of the host's own addresses.
- DNS seeds `seed1/seed2/seed3.filopow.xyz` and a checkpoint at block 27725 (from 5.2.0).

## Upgrading

Stop the node, replace `filopowd` / `filopow-cli`, start it again. No reindex is needed.
