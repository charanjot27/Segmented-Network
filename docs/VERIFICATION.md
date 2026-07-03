# Verification & Testing

Every claim in this project is backed by a screenshot in [`/screenshots`](../screenshots). This document walks through each check in the order they were run.

## 1. VLANs exist and ports are assigned

**Switch1** — `show vlan brief`

![Switch1 VLANs](../screenshots/vlan-switch1.png)

VLANs 10 (HR), 20 (Engineering), 30 (Guest), and 40 (Servers) are active. Fa0/1–Fa0/3 are assigned to their department VLANs. VLAN 40 has no local ports on Switch1 — the server hangs off Switch2.

**Switch2** — `show vlan brief`

![Switch2 VLANs](../screenshots/vlan-switch2.png)

Same VLAN database, with Fa0/4 in VLAN 40 for Server0.

## 2. Trunks are carrying all VLANs

**Switch1** — `show interfaces trunk`

![Switch1 trunks](../screenshots/trunk-switch1.png)

Two 802.1Q trunks: Gig0/1 up to the router and Gig0/2 across to Switch2. VLANs 1,10,20,30,40 active and forwarding on both.

**Switch2** — `show interface trunk`

![Switch2 trunk](../screenshots/trunk-switch2.png)

Single trunk on Gig0/2 back to Switch1, carrying the same VLAN set.

## 3. Router-on-a-stick, DHCP bindings, and pools

**CORE-RTR** — `show ip interface brief`, `show ip dhcp binding`, `show ip dhcp pool`

![Router verification](../screenshots/router-interfaces-dhcp.png)

- Sub-interfaces G0/0.10 → .40 are up/up with gateway addresses 192.168.10.1 through 192.168.40.1.
- Six DHCP bindings: two leases each in the HR, ENG, and GUEST pools (the six PCs).
- No pool for the Servers VLAN — Server0 is statically addressed at 192.168.40.10.

## 4. PCs receive addresses via DHCP

**PC0 IP configuration panel** — set to DHCP, lease received:

![PC0 DHCP](../screenshots/dhcp-pc0.png)

**HR PC** — `ipconfig`:

![HR ipconfig](../screenshots/ipconfig-hr.png)

Address 192.168.10.11/24 with default gateway 192.168.10.1 and DNS 192.168.40.10 — all handed out by the router's HR pool.

## 5. ACL enforcement — the actual security test

**Test A: Guest → HR (should FAIL)**

![ACL test - guest blocked](../screenshots/ping-acl-block.png)

A Guest PC pings an HR host (192.168.10.11) and gets `Destination host unreachable` from its own gateway, 192.168.30.1 — the router's Guest sub-interface dropping the packet on ACL 101. 100% loss. Exactly the intended behavior.

**Test B: Allowed inter-VLAN traffic (should SUCCEED)**

![ACL test - allowed path](../screenshots/ping-success.png)

Ping to 192.168.20.11 (Engineering) succeeds — replies with TTL=127, confirming one routed hop through CORE-RTR. The first packet times out due to the initial ARP resolution, which is normal in Packet Tracer.

## Result matrix

| Source | Destination | Expected | Observed |
|---|---|---|---|
| Guest (VLAN 30) | HR (VLAN 10) | Blocked | ✅ Blocked (ACL 101) |
| Guest (VLAN 30) | Servers (VLAN 40) | Blocked | ✅ Blocked (ACL 101) |
| Guest (VLAN 30) | Engineering (VLAN 20) | Allowed | ✅ Success |
| HR (VLAN 10) | Engineering (VLAN 20) | Allowed | ✅ Success |
| Any PC | DHCP lease on boot | Lease from correct pool | ✅ Verified via bindings |
