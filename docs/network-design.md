# Network Design

Design rationale for the segmented enterprise network. For the verified test results see [VERIFICATION.md](VERIFICATION.md); for the full build narrative see the blog.

![Architecture](architecture.png)

## Design goals

1. **Segmentation by department** — HR, Engineering, Guest, and Servers must live in separate layer-2 domains so that a compromise in one segment does not give free reach into another.
2. **Controlled inter-segment routing** — segments still need to communicate where legitimate (HR ↔ Engineering), so routing exists but is policy-gated.
3. **Zero-touch addressing** — every end-user device receives its IP, gateway, and DNS automatically.
4. **Defensible management plane** — encrypted remote access only, plus layer-2 protection against rogue devices.

## Topology decisions

### Two access switches, one router

Two Cisco 2960-24TT switches model a multi-closet office: each department has presence on *both* switches (HR and Engineering PCs exist on each side), which forces the design to solve VLAN extension across a trunk rather than pretending each switch equals one department. Server0 sits on Switch2 in its own VLAN.

### Router-on-a-stick over a layer-3 switch

Inter-VLAN routing is provided by a single 2911 router using 802.1Q sub-interfaces on one physical link:

| Sub-interface | VLAN | Gateway |
|---|---|---|
| G0/0.10 | 10 (HR) | 192.168.10.1 |
| G0/0.20 | 20 (Engineering) | 192.168.20.1 |
| G0/0.30 | 30 (Guest) | 192.168.30.1 |
| G0/0.40 | 40 (Servers) | 192.168.40.1 |

Chosen because: (a) it demonstrates 802.1Q tagging end-to-end, (b) it centralizes routing *and* policy (the ACL) on one device, and (c) it's the classic small-office pattern. Trade-off: the single trunk is a bandwidth and availability bottleneck — the documented upgrade path is SVIs on a layer-3 switch.

## Addressing plan

| VLAN | Name | Network | Gateway | Assignment |
|---|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 | DHCP pool `HR` |
| 20 | Engineering | 192.168.20.0/24 | 192.168.20.1 | DHCP pool `ENG` |
| 30 | Guest | 192.168.30.0/24 | 192.168.30.1 | DHCP pool `GUEST` |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 | Static (Server0 = 192.168.40.10) |

Conventions: `.1` is always the gateway; `.1–.10` are excluded from DHCP for infrastructure; the DNS server handed out by every pool is 192.168.40.10. The Servers VLAN deliberately has **no DHCP pool** — servers should have stable, documented addresses.

## Security design

### Policy

> Guests may use general services but must never reach HR machines or the server segment.

### Enforcement — ACL 101

Placed **inbound on G0/0.30** (the Guest gateway), so illegitimate traffic is dropped at the earliest possible routed point and never transits the router:

```
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
access-list 101 permit ip any any
```

Two properties of IOS ACLs shape this list: evaluation is top-down first-match, and every list ends in an implicit `deny any` — the explicit final permit is what keeps allowed Guest traffic (e.g. to Engineering) flowing.

### Management plane

- SSH v2 only on VTY lines (`transport input ssh`), local credentials, RSA keys, domain `lab.local`. Telnet is disabled entirely.
- Port security on every access port: max 1 MAC, sticky learning, violation → shutdown. A rogue device swap takes the port down instead of joining the VLAN.

## Known limitations / future work

- Single router and single inter-switch trunk = single points of failure. Next iteration: layer-3 switch with SVIs + redundant uplinks.
- Static routing only; OSPF planned when a second site is added.
- No IoT/wireless segment yet — planned as VLAN 50 with its own policy.
