# FortiGate Network Security Project

We built a headquarters (HQ) and branch lab for the Creativa FortiOS 7.6 Administrator graduation project. We connected the two LANs with a route-based IPsec VPN and tested local user authentication, static URL filtering, and HTTP file filtering at HQ.

The [editable Word report](Documentation/FortiGate-Graduation-Project.docx) is the main project documentation. The [PDF copy](Documentation/FortiGate-Graduation-Project.pdf) has the same report and screenshots.

## Lab topology

We ran two FortiGate KVM appliances on EVE-NG in VMware Workstation Pro. Both ran FortiOS 7.6.8 build 3744 under Permanent Evaluation licenses. Kali Linux at HQ provided a browser for the authentication and filtering tests. The branch used VPCS.

The diagram shows the final lab layout described in the report.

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

The available EVE-NG screenshot shows the original WAN layout before we added Cloud0 and switched HQ to Kali.

![Original EVE-NG topology showing the WAN bridge, both FortiGates, and the two endpoints](Screenshots/eve-ng-original-topology.png)

## Firewall policies and routing

The evaluation license limited each firewall to three policies. We used one Internet policy with source NAT and two VPN policies with NAT disabled. Each firewall had a static route through its tunnel to the remote LAN. Both routes were active at administrative distance 10.

![HQ firewall policy list showing the Internet policy and the two VPN directions](Screenshots/hq-final-firewall-policies.png)

[View the final Branch firewall policies](Screenshots/branch-final-firewall-policies.png)

## VPN and local authentication

Both IPsec phases came up. We received 10 of 10 ping replies from HQ to Branch and five replies in the reverse direction. Each tunnel monitor showed its traffic counter increase to 2.52 kB.

![HQ Kali ping receives all ten replies from the Branch endpoint](Screenshots/vpn-hq-to-branch.png)

[View the Branch-to-HQ ping](Screenshots/vpn-branch-to-hq.png)

At HQ, we added the local group `HQ-Employees` to the existing Internet policy. The portal rejected an incorrect login, a valid login appeared in Firewall Users, and clearing the session prompted another login. The evaluation VPN proposal used legacy encryption, and we used HTTP for the portal during isolated lab testing.

![HQ firewall user monitor shows the authenticated local user and group](Screenshots/hq-authenticated-user.png)

## Web and file filtering

The static URL rule blocked `example.com` and its favicon. The HTTP file rule blocked the `HW2Data.zip` download. NeverSSL still loaded. The File Filter rule also listed EXE, which we left outside the transfer test.

![FortiGate block page identifies the static URL rule for example.com](Screenshots/hq-web-filter-block.png)

![Web Filter events show the site and favicon blocks for the local HQ user](Screenshots/hq-web-filter-events.png)

![FortiGate blocks the HW2Data.zip download](Screenshots/hq-file-filter-block.png)

![File Filter events show three blocked HTTP ZIP transfers](Screenshots/hq-file-filter-events.png)
