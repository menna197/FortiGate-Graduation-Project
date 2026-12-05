# FortiGate Network Security Project

A headquarters (HQ) and branch lab built for the Creativa FortiOS 7.6 Administrator graduation project. The two LANs are connected with a route-based IPsec VPN. At HQ, the lab also covers local user authentication, static URL filtering, and HTTP file filtering.

The [editable Word report](Documentation/FortiGate-Graduation-Project.docx) is the main project documentation. The [PDF copy](Documentation/FortiGate-Graduation-Project.pdf) has the same report and screenshots.

## Lab topology

Two FortiGate KVM appliances run on EVE-NG inside VMware Workstation Pro. Both run FortiOS 7.6.8 build 3744 under Permanent Evaluation licenses. A Kali Linux machine at HQ provides the browser for the authentication and filtering tests. The branch endpoint is a VPCS.

```mermaid
flowchart LR
    Kali["HQ Kali<br/>192.168.10.10/24"] ---|"HQ LAN · port2"| HQ["FGT-HQ"]
    HQ ---|"port1 · 10.0.0.1/24"| WAN["WAN bridge"]
    WAN ---|"port1 · 10.0.0.2/24"| Branch["FGT-Branch"]
    Branch ---|"port2 · Branch LAN"| VPCS["Branch VPCS<br/>192.168.20.10/24"]
    HQ -. Route-based IPsec .-> Branch
    HQ ---|"port3 · DHCP"| Cloud["EVE-NG Cloud0"]
    Branch ---|"port3 · DHCP"| Cloud
    Cloud --- NAT["VMware NAT<br/>192.168.23.2"]
```

![EVE-NG topology showing both FortiGates, the WAN bridge, the MGMT cloud, and the two endpoints](Screenshots/eve-ng-topology.png)

## Firewall policies and routing

The evaluation license limits each firewall to three policies. Each firewall uses one Internet policy with source NAT and two VPN policies with NAT disabled. Each firewall also has a static route through its tunnel to the remote LAN, and both routes are active at administrative distance 10.

![HQ firewall policy list showing the Internet policy and the two VPN directions](Screenshots/hq-final-firewall-policies.png)

[View the final Branch firewall policies](Screenshots/branch-final-firewall-policies.png)

## Site-to-site IPsec VPN

The two sites are joined by a custom route-based IPsec tunnel over the WAN bridge (port1). Each firewall has one tunnel interface, and the Phase 2 selectors mirror each other.

| Setting | HQ | Branch |
|---|---|---|
| Tunnel name | `ToBranch` | `ToHQ` |
| Remote gateway | 10.0.0.2 | 10.0.0.1 |
| Phase 2 local / remote | 192.168.10.0/24 / 192.168.20.0/24 | 192.168.20.0/24 / 192.168.10.0/24 |

Both ends use the same settings:

- IKE version 1, Aggressive Mode, pre-shared key authentication
- Phase 1 proposal: DES with SHA256, Diffie-Hellman groups 20 and 21, key lifetime 86400 seconds
- Phase 2: DES with SHA256, PFS and replay detection enabled, DH groups 20 and 21
- NAT Traversal disabled and Dead Peer Detection set to On Idle

The evaluation license restricts the available encryption options, so this lab uses DES and IKEv1 Aggressive Mode. This configuration is for isolated lab use only. A production deployment should use IKEv2 with a strong proposal such as AES-GCM.

![HQ VPN tunnel authentication and Phase 1 settings](Screenshots/vpn-hq-phase1-auth.png)

![HQ Phase 1 key lifetime and the Phase 2 selector for ToBranch](Screenshots/vpn-hq-phase1-phase2.png)

### Verification

Both phases came up. HQ received 10 of 10 ping replies from the Branch endpoint, and the Branch endpoint received five replies in the reverse direction. Each tunnel monitor showed its traffic counter increase to 2.52 kB.

![HQ IPsec monitor with Phase 1 and Phase 2 up and 2.52 kB transferred](Screenshots/vpn-hq-tunnel-monitor.png)

![HQ Kali ping receives all ten replies from the Branch endpoint](Screenshots/vpn-hq-to-branch.png)

[View the Branch IPsec monitor](Screenshots/vpn-branch-tunnel-monitor.png)

[View the Branch-to-HQ ping](Screenshots/vpn-branch-to-hq.png)

## Local authentication

The local group `HQ-Employees` is added to the existing HQ Internet policy. The captive portal rejects an incorrect login, a valid login appears in Firewall Users, and clearing the session prompts for a login again. The portal runs over HTTP during isolated lab testing.

![HQ firewall user monitor shows the authenticated local user and group](Screenshots/hq-authenticated-user.png)

## Web and file filtering

The static URL rule blocks `example.com` and its favicon. The HTTP file rule blocks the `HW2Data.zip` download. NeverSSL still loads. The File Filter rule also lists EXE, which was not part of the transfer test.

![FortiGate block page identifies the static URL rule for example.com](Screenshots/hq-web-filter-block.png)

![Web Filter events show the site and favicon blocks for the local HQ user](Screenshots/hq-web-filter-events.png)

![FortiGate blocks the HW2Data.zip download](Screenshots/hq-file-filter-block.png)

![File Filter events show three blocked HTTP ZIP transfers](Screenshots/hq-file-filter-events.png)
