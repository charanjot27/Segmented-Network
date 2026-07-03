# Cisco Enterprise Network — VLANs, Inter-VLAN Routing, DHCP, ACLs & SSH

A segmented enterprise network built in **Cisco Packet Tracer**: four department VLANs, router-on-a-stick inter-VLAN routing, per-VLAN DHCP, an ACL enforcing Guest isolation, and a hardened (SSH-only) management plane with switch port security.

**The complete lab is included as [`Cisco_Enterprise_Network.pkt`](Cisco_Enterprise_Network.pkt) — open it and everything below is live.**

![Topology](screenshots/topology.png)

## Features

- **4 VLANs** — HR (10), Engineering (20), Guest (30), Servers (40) — spanning two switches over an 802.1Q trunk
- **Router-on-a-stick** — one physical router link, four logical gateways via dot1Q sub-interfaces
- **DHCP on the router** — one pool per user VLAN; PCs get IP, gateway, and DNS automatically
- **ACL-enforced security policy** — Guest cannot reach HR or Servers; everything else flows
- **SSH-only remote management** — Telnet disabled, RSA keys, local login
- **Port security** — max 1 sticky MAC per access port, violation → shutdown

## Network topology

```
                        CORE-RTR (2911)
                            | G0/0  ← 802.1Q sub-interfaces .10 .20 .30 .40
                            | G0/1
      Switch1 (2960) ================= Switch2 (2960)
      |       |      |   G0/2     G0/2  |     |     |       |
     PC0     PC1    PC2                PC3   PC4   PC5   Server0
     HR      ENG   Guest               HR    ENG  Guest  192.168.40.10
   (Fa0/1) (Fa0/2)(Fa0/3)                                 (Fa0/4, static)
```

A full architecture diagram with the security policy annotated is in [`docs/architecture.png`](docs/architecture.png), and the design rationale in [`docs/network-design.md`](docs/network-design.md).

## IP addressing table

| Device | Interface | IP address | Notes |
|---|---|---|---|
| CORE-RTR | G0/0.10 | 192.168.10.1/24 | HR gateway |
| CORE-RTR | G0/0.20 | 192.168.20.1/24 | Engineering gateway |
| CORE-RTR | G0/0.30 | 192.168.30.1/24 | Guest gateway (ACL 101 in) |
| CORE-RTR | G0/0.40 | 192.168.40.1/24 | Servers gateway |
| PC0–PC5 | Fa0 | DHCP (.11+) | Per-VLAN pools, DNS 192.168.40.10 |
| Server0 | Fa0 | 192.168.40.10/24 | Static — also the DNS server |

`.1–.10` of each user subnet is excluded from DHCP for infrastructure.

## VLAN table

| VLAN | Name | Network | Switch1 ports | Switch2 ports |
|---|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | Fa0/1 | Fa0/1 |
| 20 | Engineering | 192.168.20.0/24 | Fa0/2 | Fa0/2 |
| 30 | Guest | 192.168.30.0/24 | Fa0/3 | Fa0/3 |
| 40 | Servers | 192.168.40.0/24 | — | Fa0/4 |
| — | Trunks (802.1Q) | — | G0/1 (router), G0/2 | G0/2 |

## Security features

**ACL 101** — applied inbound on the Guest gateway (G0/0.30):

```
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255   ! Guest → HR
access-list 101 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255   ! Guest → Servers
access-list 101 permit ip any any                                        ! everything else
```

**SSH** — `ip domain-name lab.local`, RSA keys, SSH v2, `transport input ssh` on VTY 0–4, local login. No Telnet.

**Port security** — every access port: `maximum 1`, `mac-address sticky`, `violation shutdown`.

Full configs: [`configs/router-config.txt`](configs/router-config.txt) · [`configs/switch1-config.txt`](configs/switch1-config.txt) · [`configs/switch2-config.txt`](configs/switch2-config.txt)

## Screenshots

| What | File |
|---|---|
| Topology | [`screenshots/topology.png`](screenshots/topology.png) |
| VLANs on Switch1 / Switch2 | [`vlan-switch1.png`](screenshots/vlan-switch1.png) · [`vlan-switch2.png`](screenshots/vlan-switch2.png) |
| Trunks | [`trunk-switch1.png`](screenshots/trunk-switch1.png) · [`trunk-switch2.png`](screenshots/trunk-switch2.png) |
| Router sub-interfaces + DHCP bindings/pools | [`router-interfaces-dhcp.png`](screenshots/router-interfaces-dhcp.png) |
| PC DHCP lease / ipconfig | [`dhcp-pc0.png`](screenshots/dhcp-pc0.png) · [`ipconfig-hr.png`](screenshots/ipconfig-hr.png) |
| ACL blocking Guest → HR | [`ping-acl-block.png`](screenshots/ping-acl-block.png) |
| Allowed inter-VLAN ping | [`ping-success.png`](screenshots/ping-success.png) |

## Verification / testing

| Test | Expected | Result |
|---|---|---|
| Guest → HR ping | Blocked by ACL 101 |  `Destination host unreachable` from 192.168.30.1 |
| Guest → Servers ping | Blocked by ACL 101 | Blocked |
| Guest → Engineering ping | Allowed |  Replies, TTL=127 (one routed hop) |
| HR → Engineering ping | Allowed | Success |
| PCs on boot | DHCP lease from correct pool | 6 bindings across HR/ENG/GUEST pools |
| `show interfaces trunk` | VLANs 10,20,30,40 forwarding |  Both switches |

Screenshot-by-screenshot walkthrough: [`docs/VERIFICATION.md`](docs/VERIFICATION.md)

## How to open the .pkt file

1. Install **Cisco Packet Tracer 8.2 or later** (free with a [Cisco Networking Academy](https://www.netacad.com/courses/packet-tracer) account).
2. Download / clone this repo and open `Cisco_Enterprise_Network.pkt` (File → Open, or double-click).
3. Wait a few seconds for interfaces to converge (link lights turn green).
4. Click any PC → **Desktop → Command Prompt** to run the pings from the verification section, or click a switch/router → **CLI** to inspect the config (`show vlan brief`, `show ip interface brief`, `show ip dhcp binding`, `show access-lists`).
5. To test SSH: from a PC's command prompt, `ssh -l admin 192.168.10.1`.

## Repository structure

```
Cisco-Enterprise-Network/
├── Cisco_Enterprise_Network.pkt    the live lab
├── README.md
├── LICENSE
├── docs/
│   ├── architecture.png           # annotated architecture diagram
│   ├── topology.png
│   ├── network-design.md          # design rationale & trade-offs
│   └── VERIFICATION.md            # screenshot-by-screenshot testing
├── screenshots/                   # CLI + GUI evidence
└── configs/
    ├── router-config.txt
    ├── switch1-config.txt
    └── switch2-config.txt
```

> The `.txt` configs are cleaned-up reconstructions organized for readability; the `.pkt` file and screenshots are the ground truth.

## Roadmap

- Layer-3 switch (SVIs) in place of router-on-a-stick
- OSPF with a second site
- IoT subnet (VLAN 50) with automation logic

## License

MIT — see [LICENSE](LICENSE).

---

*Built by Charanjot Singh · [GitHub](https://github.com/charanjot27) · [Portfolio](https://charanjot.netlify.app) · [LinkedIn](https://linkedin.com/in/charanjot-singh)*
    Found this useful? Give the repo a ⭐ 
