# Troubleshooting #11: Branch Reaches the Provider but No Datacenter Apps

_Level: Medium — BuildTheNet 3D Sandbox troubleshooting — Static routing_

**Status: Verified.** Completed on 2026-12-16; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-16. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Branch PCs ping the provider edge (203.0.113.1) but every datacenter application times out.

Engineering Ticket #203: Branch-Router was factory-reset and restored from a partial backup last night. Branch-PC can ping the provider edge at 203.0.113.1, but every application in the datacenter (10.200.0.0/24) times out. The provider confirms it still routes 192.168.10.0/24 to the branch.

_Area: Static routing_

## Required resolution

Restore branch access to DC-App on Branch-Router. The provider's router is not yours to change.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Branch-PC to DC-App works | Passed | Sandbox check |
| 2 | Branch-PC to WAN-Provider-PE still works | Passed | Sandbox check |
| 3 | Branch-PC keeps its documented addressing | Passed | Sandbox check |
| 4 | DC-App keeps its documented addressing | Passed | Sandbox check |
| 5 | WAN-Provider-PE's configuration is left alone (not yours to change) | Passed | Sandbox check |

## Root cause

Branch-Router lost its default route to the provider in the reset, so it has no route to 10.200.0.0/24.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner changed the configuration of 1 device.

**Branch-Router**

```diff
+ ip route 10.200.0.0 255.255.255.0 203.0.113.1
```

## Result

Every check passed on this snapshot:

> Branch-Router has a path to the datacenter again and Branch-PC reaches DC-App.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Branch-PC | FastEthernet0 | 192.168.10.10/24 | 255.255.255.0 | VLAN 1 | 192.168.10.1 |
| Branch-Router | GigabitEthernet0/0 | 192.168.10.1/24 | 255.255.255.0 | routed |  |
| Branch-Router | GigabitEthernet0/1 | 203.0.113.2/30 | 255.255.255.252 | routed |  |
| WAN-Provider-PE | GigabitEthernet0/0 | 203.0.113.1/30 | 255.255.255.252 | routed |  |
| WAN-Provider-PE | GigabitEthernet0/1 | 10.200.0.1/24 | 255.255.255.0 | routed |  |
| DC-App | FastEthernet0 | 10.200.0.20/24 | 255.255.255.0 | VLAN 1 | 10.200.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Branch-Router](configs/Branch-Router.txt)
- [WAN-Provider-PE](configs/WAN-Provider-PE.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
