<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Site-to-site VPN with GRE over IPsec and IKEv1</h1>

[Video](https://youtu.be/opI3pn_s4aI) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](scripts/)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

R1 and R2 route both LANs through a GRE tunnel in GNS3. The WAN access lists match GRE protocol `47` between the two public endpoints. IKEv1 negotiates the security associations and IPsec protects the encapsulated packets.

## Contents

1. [Overview](#overview)
2. [Lab objective](#lab-objective)
3. [GNS3 topology](#gns3-topology)
4. [Repository structure](#repository-structure)
5. [Concepts used](#concepts-used)
6. [How the three tunnel designs differ](#how-the-three-tunnel-designs-differ)
7. [IP addressing](#ip-addressing)
8. [VLANs](#vlans)
9. [Parameters](#parameters)
10. [Traffic protected by IPSec](#traffic-protected-by-ipsec)
11. [Configuration](#configuration)
12. [Device configuration files](#device-configuration-files)
13. [Packet flow](#packet-flow)
14. [Connectivity tests](#connectivity-tests)
15. [Verification commands](#verification-commands)
16. [Expected result](#expected-result)
17. [Result](#result)

## Overview

This repository contains the configuration, evidence and documentation for an **IKEv1 site-to-site IPsec VPN with a GRE tunnel**.

The purpose of the lab is to connect two different LANs.

```text
LAN A: 192.168.45.0/24
LAN B: 192.168.84.0/24
```

A GRE tunnel was configured between R1 and R2 and then protected by IPsec using IKEv1.

```text
GRE creates the tunnel.
IPsec protects the tunnel.
IKEv1 negotiates IPsec security.
```

## Lab objective

The aim of this lab is to configure and validate a point-to-point site-to-site VPN using a GRE tunnel protected by IPsec with IKEv1.

- A topology with two VPN peers.
- An ISP router providing transit.
- One LAN at each site.
- A GRE tunnel between R1 and R2.
- Logical addressing on Tunnel0.
- Static routes to remote networks through GRE.
- IKEv1 for security negotiation.
- IPsec protection for GRE traffic.
- A crypto map on the WAN interface.
- Connectivity tests between PC-A and PC-B.
- Verification of the tunnel, IKEv1 and IPsec using show commands.

## GNS3 topology

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![General topology](images/01-topologia-general-vpn-ikev1-tunnel-gre.png)

The diagram identifies the LANs and the WANs connected by the ISP. To follow a packet, distinguish PC-B’s final address, the GRE route’s next hop and the WAN destination of the tunnel. R1’s configuration lists all three separately.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`scripts/`](scripts/) | Routers, switches, hosts and commands for checking the routes and GRE tunnel. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 26 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

### Files by device

- **ISP** · [`ISP.cfg`](scripts/ISP.cfg)
- **PC-A** · [`PC-A.cfg`](scripts/PC-A.cfg)
- **PC-B** · [`PC-B.cfg`](scripts/PC-B.cfg)
- **R1** · [`R1-IKEv1-Tunnel-GRE.cfg`](scripts/R1-IKEv1-Tunnel-GRE.cfg)
- **R2** · [`R2-IKEv1-Tunnel-GRE.cfg`](scripts/R2-IKEv1-Tunnel-GRE.cfg)
- **SW1** · [`SW1.cfg`](scripts/SW1.cfg)
- **SW2** · [`SW2.cfg`](scripts/SW2.cfg)
- **Verification commands** · [`Verification-Commands.txt`](scripts/Verification-Commands.txt)

## Concepts used

### VPN

A VPN, or virtual private network, allows establishing secure communication between two points through a network that is not necessarily reliable. In this lab, the intermediate network is represented by the ISP router.

The VPN allows LAN A and LAN B to communicate as if they were connected privately, even though the traffic traverses an intermediate network.

### Site-to-Site VPN

This site-to-site VPN connects the two lab networks.

```text
LAN A behind R1
LAN B behind R2
```

This simulates a scenario where two branches of a company need to communicate securely.

### GRE

GRE means Generic Routing Encapsulation. It is a protocol that allows creating a logical tunnel between two routers.

In this environment, GRE is used to create the interface `Tunnel0` between R1 and R2:

```text
R1 Tunnel0: 172.16.84.1/30
R2 Tunnel0: 172.16.84.2/30
```

GRE encapsulates the packets routed to the virtual interface. IPsec provides encryption.

### IPSec

IPSec is the set of protocols responsible for protecting IP traffic through encryption, authentication, and integrity.

The ACL selects the GRE packets that IPsec protects between the routers’ WAN addresses.

```text
R1 WAN: 20.25.8.46
R2 WAN: 20.25.8.50
```

This means that the traffic from the LANs travels inside GRE, and GRE travels protected by IPSec.

### IKEv1

IKEv1 is responsible for negotiating the security parameters between R1 and R2 before IPSec can protect the traffic.

In this environment, the following was used:

- AES 256 for encryption.
- SHA for integrity.
- Pre-shared key authentication.
- Diffie-Hellman group 14.
- Lifetime of 86400 seconds.

The IKEv1 `state` and `status` columns show the negotiation state. Check the IPsec counters separately for evidence of protected traffic.

```text
QM_IDLE ACTIVE
```

## How the three tunnel designs differ

### VPN Policy-Based

In the policy-based VPN, an ACL selects traffic between the LANs. The crypto map on the WAN references that ACL.

```text
Policy-Based = inter-LAN ACL + Crypto Map
```

In this mode, `Tunnel0` is not used. The traffic is encrypted if it matches the interesting traffic ACL.

### VPN Route-Based

In the route-based VPN, static routes select a virtual tunnel interface (VTI) with an IPsec profile.

```text
Route-Based = Tunnel0 VTI + IPSec Profile + routes
```

The VTI uses IPsec directly without GRE encapsulation.

### VPN with GRE Tunnel

In this lab the route selects `Tunnel0` and GRE encapsulates the packet. The WAN map selects that GRE traffic for IPsec.

```text
Tunnel GRE = Tunnel0 GRE + routes + Crypto Map protecting GRE
```

The main difference is that here GRE creates the tunnel, and IPSec encrypts the GRE traffic. In the output of `show crypto ipsec sa`, the protected traffic appears as protocol `47`, which corresponds to GRE.

## IP addressing

| Device | Interface | IP address | Function |
|---|---|---|---|
| PC-A | e0 | 192.168.45.10/24 | LAN A Host |
| R1 | Gi0/1 | 192.168.45.1/24 | LAN A Gateway |
| R1 | Gi0/0 | 20.25.8.46/30 | WAN towards ISP |
| R1 | Tunnel0 | 172.16.84.1/30 | Local end of the GRE tunnel |
| ISP | Gi0/0 | 20.25.8.45/30 | Link towards R1 |
| ISP | Gi0/1 | 20.25.8.49/30 | Link towards R2 |
| R2 | Gi0/0 | 20.25.8.50/30 | WAN towards ISP |
| R2 | Gi0/1 | 192.168.84.1/24 | LAN B Gateway |
| R2 | Tunnel0 | 172.16.84.2/30 | Remote end of the GRE tunnel |
| PC-B | e0 | 192.168.84.10/24 | LAN B Host |

The network `172.16.84.0/30` is used exclusively for the GRE tunnel. It does not belong to LAN A, does not belong to LAN B, and also does not belong to the ISP network. Its function is to allow R1 and R2 to have a logical point-to-point link.

## VLANs

Although the VPN is configured on the routers, the switches keep the local networks separated through VLANs.

| Switch | VLAN | Name | Uso |
|---|---:|---|---|
| SW1 | 10 | LAN_A | Local segment of site A |
| SW2 | 20 | LAN_B | Local segment of site B |

SW1 connects the PC-A to R1 on VLAN 10. SW2 connects the PC-B to R2 on VLAN 20.

## Parameters

| Parameter | Value Used | Description |
|---|---|---|
| Type of VPN | IPSec Site-to-Site | VPN between two remote sites |
| Design | GRE + IPSec | GRE creates the tunnel and IPSec protects it |
| IKE Version | IKEv1 | Classic ISAKMP negotiation |
| Authentication | Pre-Shared Key | Both peers use the same key |
| Key | `<LAB_KEY>` | Shared key between R1 and R2 |
| IKE Encryption | AES-256 | Encryption for the IKEv1 negotiation |
| Hash | SHA | IKE Phase Integrity |
| Diffie-Hellman | Group 14 | Secure Key Exchange |
| Lifetime | 86400 seconds | Lifetime of the ISAKMP policy |
| Tunnel | GRE | Logical tunnel between R1 and R2 |
| GRE Network | 172.16.84.0/30 | Logical network of the tunnel |
| Transform-set | TS-IKEV1-GRE | Set of IPSec transformations |
| IPSec | ESP-AES 256 / ESP-SHA-HMAC | Encryption and integrity of protected traffic |
| IPSec Mode | Transport | Protects the GRE traffic between the WANs |
| ACL | 120 | Identifies the protected GRE traffic |
| Crypto map | MAP-IKEV1-GRE | Applies IPSec over the WAN interface |

## Traffic protected by IPSec

In this environment, IPSec protects the GRE traffic between the WAN interfaces of the routers.

| Router | ACL | Protected traffic |
|---|---:|---|
| R1 | 120 | permit gre host 20.25.8.46 host 20.25.8.50 |
| R2 | 120 | permit gre host 20.25.8.50 host 20.25.8.46 |

Read `permit gre host` from left to right. The first address is the local WAN and the second is the remote WAN. The LAN addresses remain inside the GRE packet.

## Configuration

The editor blocks show the instructions prepared for the lab. IOS and VPCS screenshots document the results. `<LAB_KEY>` stands in for the key in the examples. Keep actual values out of shared output.

### Basic configuration of R1

First, the router's name was configured and automatic DNS lookup was disabled:

```cisco
hostname R1-IKEv1-GRE-Tunnel
no ip domain-lookup
```

The prompt identifies R1. The files include `no ip domain-lookup` to disable automatic lookups. A later R2 capture shows a lookup attempt at that router’s prompt.

### Configuration of the WAN interface of R1

The WAN interface of R1 connects to the ISP:

```cisco
interface GigabitEthernet0/0
 description WAN-HACIA-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

This interface uses the IP `20.25.8.46/30`. That address is important because it functions as the real source of the GRE tunnel and as the local endpoint for IPSec.

### Configuration of the LAN interface of R1

The LAN interface of R1 connects to SW1 and functions as the gateway of PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-HACIA-SW1-G0/0
 ip address 192.168.45.1 255.255.255.0
 no shutdown
```

PC-A uses `192.168.45.1` as the gateway to communicate with LAN B.

### Default route to the ISP

R1 needs a default route to reach the WAN of R2 through the ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 20.25.8.45
```

Without this route, R1 would not have a way to reach `20.25.8.50`, which is the WAN IP of R2.

#### Set the two physical interfaces on R1

Configure `20.25.8.46/30` and `192.168.45.1/24`. The route via `20.25.8.45` lets R1 reach the public address of R2 before GRE is active.

![Set the two physical interfaces on R1](images/steps/set-the-two-physical-interfaces-on-r1.png)

### Configuration of the GRE tunnel on R1

The GRE tunnel was configured on the interface `Tunnel0`:

```cisco
interface Tunnel0
 description TUNEL-GRE-HACIA-R2
 ip address 172.16.84.1 255.255.255.252
 tunnel source GigabitEthernet0/0
 tunnel destination 20.25.8.50
 tunnel mode gre ip
 no shutdown
```

The IP `172.16.84.1/30` identifies R1 within the GRE tunnel.

The command `tunnel source GigabitEthernet0/0` indicates that the tunnel exits through the WAN of R1.

The command `tunnel destination 20.25.8.50` indicates that the tunnel terminates in the WAN of R2.

The command `tunnel mode gre ip` specifies that the tunnel will be GRE over IPv4.

### Route to LAN B via the GRE tunnel

To allow R1 to reach LAN B, a static route was configured toward the remote end of the tunnel:

```cisco
ip route 192.168.84.0 255.255.255.0 172.16.84.2
```

This route indicates that all traffic destined for `192.168.84.0/24` must be sent to `172.16.84.2`, which is the Tunnel0 of R2.

#### Route the remote LAN through GRE

The highlighted `172.16.84.1/30` belongs to R1. The next hop for `192.168.84.0/24` is `172.16.84.2` on GRE. The outer tunnel destination is `20.25.8.50` on the WAN.

![Route the remote LAN through GRE](images/steps/route-the-remote-lan-through-gre.png)

### IKEv1 Configuration

An IKEv1 policy was configured on R1:

```cisco
crypto isakmp policy 10
 encr aes 256
 hash sha
 authentication pre-share
 group 14
 lifetime 86400
```

This block defines the security parameters used for the negotiation:

- `encr aes 256`: uses AES 256-bit for encryption.
- `hash sha`: uses SHA for integrity.
- `authentication pre-share`: uses pre-shared key.
- `group 14`: uses Diffie-Hellman group 14.
- `lifetime 86400`: defines the lifetime of the negotiation.

#### Set IKEv1 policy 10

R1 uses `encr aes 256`, `hash sha`, pre-shared authentication and group `14`. Both peers use a lifetime of `86400` seconds.

![Set IKEv1 policy 10](images/steps/set-ikev1-policy-10.png)

### Pre-shared key

The pre-shared key was configured pointing toward the WAN of R2:

```cisco
crypto isakmp key <LAB_KEY> address 20.25.8.50
```

The same key must exist on R2 pointing toward the WAN of R1. If the key does not match, IKEv1 does not establish correctly.

### Transform-set IPSec

The transform-set defines how IPSec will protect the traffic:

```cisco
crypto ipsec transform-set TS-IKEV1-GRE esp-aes 256 esp-sha-hmac
 mode transport
```

We use `mode transport` because IPSec is protecting GRE traffic between two WAN endpoints. GRE already encapsulates LAN traffic, and IPSec protects that GRE packet.

### ACL to protect GRE

ACL 120 identifies the GRE traffic that must be protected by IPSec:

```cisco
access-list 120 remark PROTEGER_TRAFICO_GRE_ENTRE_R1_Y_R2
access-list 120 permit gre host 20.25.8.46 host 20.25.8.50
```

This ACL does not directly select `192.168.45.0/24` towards `192.168.84.0/24`. In this environment, the ACL selects GRE between `20.25.8.46` and `20.25.8.50`.

#### Match GRE between the WAN endpoints

The transform set uses `mode transport`. ACL `120` matches GRE packets from `20.25.8.46` to `20.25.8.50`.

![Match GRE between the WAN endpoints](images/steps/match-gre-between-the-wan-endpoints.png)

### Crypto map to protect GRE

The crypto map binds the remote peer, the transform-set, and ACL 120:

```cisco
crypto map MAP-IKEV1-GRE 10 ipsec-isakmp
 description IPSEC-PROTEGIENDO-GRE-HACIA-R2
 set peer 20.25.8.50
 set transform-set TS-IKEV1-GRE
 match address 120
```

This crypto map indicates that the GRE traffic identified by ACL 120 will be protected with IPSec towards the peer `20.25.8.50`.

### Application of crypto map on the WAN

Finally, the crypto map was applied on the WAN interface:

```cisco
interface GigabitEthernet0/0
 crypto map MAP-IKEV1-GRE
```

This is mandatory because GRE traffic exits through the WAN interface of R1. If the crypto map is not applied on the WAN, IPSec does not protect the tunnel.

#### Attach the crypto map to R1

On R1, `match address 120` links the ACL to `MAP-IKEV1-GRE`. The same map name appears under `GigabitEthernet0/0` and in the IPsec output. The template ends with `write memory`.

![Attach the crypto map to R1](images/steps/attach-the-crypto-map-to-r1.png)

## Device configuration files

The sections below identify devices by role. In the configuration directory, look for filenames ending in `R1-IKEv1-Tunnel-GRE_P3.cfg` and `R2-IKEv1-Tunnel-GRE_P3.cfg`. The router prompts end in `GRE-Tunnel`.

### R1 and the path to LAN B

This script configures R1 as the primary peer of the GRE over IPSec VPN.

On R1, the following is configured:

- WAN interface towards the ISP.
- LAN interface towards SW1.
- Default route towards the ISP.
- Interface `Tunnel0` in GRE mode.
- Route towards LAN B through the GRE tunnel.
- IKEv1 policy.
- Pre-shared key towards R2.
- IPSec transform-set in transport mode.
- ACL 120 to protect GRE traffic.
- Crypto map applied on the WAN.

### R2 and the return route

This script configures R2 as the second peer of the VPN.

In R2, the same logic used in R1 is applied, but in the opposite direction. R2 uses `172.16.84.2/30` on Tunnel0, points its tunnel towards `20.25.8.46`, and routes LAN A through `172.16.84.1`.

#### Reverse the tunnel endpoints on R2

Assign `172.16.84.2` to the GRE interface and set `20.25.8.46` as the tunnel destination. Reach LAN A through `172.16.84.1`.

![Reverse the tunnel endpoints on R2](images/steps/reverse-the-tunnel-endpoints-on-r2.png)

#### Configure the other end on R2

R2 uses `20.25.8.50` on its WAN and `192.168.84.1` on its LAN. Its default next hop is `20.25.8.49`.

![Configure the other end on R2](images/steps/configure-the-other-end-on-r2.png)

#### Reverse the GRE selector on R2

ACL `120` now selects traffic from `20.25.8.50` to `20.25.8.46`. The crypto map on R2 uses the public IP of R1 as the peer.

![Reverse the GRE selector on R2](images/steps/reverse-the-gre-selector-on-r2.png)

### ISP router

The ISP only has addressing on its interfaces:

```text
20.25.8.45/30 to R1
20.25.8.49/30 to R2
```

No has configured IKEv1, IPSec, or GRE. Its function is to simulate the intermediate network.

#### Activate the ISP transit links

The two `/30` links terminate on `20.25.8.45` and `20.25.8.49`. Use `no shutdown` on each interface.

![Activate the ISP transit links](images/steps/activate-the-isp-transit-links.png)

### Access switches SW1 and SW2

SW1 contains VLAN 10 for LAN A. SW2 contains VLAN 20 for LAN B. Both switches operate as access switches.

#### Assign VLAN 10 to SW1

Put the router and workstation interfaces in `LAN_A`. Enable PortFast on the port facing PC-A.

![Assign VLAN 10 to SW1](images/steps/assign-vlan-10-to-sw1.png)

#### Assign VLAN 20 to SW2

On SW2, set both access ports to VLAN `20`. The descriptions distinguish the R2 link from the PC-B link.

![Assign VLAN 20 to SW2](images/steps/assign-vlan-20-to-sw2.png)

### Hosts PC-A and PC-B

PC-A uses the IP `192.168.45.10/24` with gateway `192.168.45.1`.

PC-B uses the IP `192.168.84.10/24` with gateway `192.168.84.1`.

These PCs are used to validate communication between both LANs.

## Packet flow

The expected path for a request from PC-A to PC-B is as follows.

1. PC-A attempts to communicate with PC-B.
2. The traffic arrives at R1.
3. R1 checks its routing table.
4. R1 finds that LAN B `192.168.84.0/24` is reachable via `172.16.84.2`.
5. The traffic enters the GRE tunnel.
6. GRE encapsulates the original traffic.
7. ACL `120` selects GRE between `20.25.8.46` and `20.25.8.50`.
8. If security associations are needed, the routers negotiate them using IKEv1.
9. IPSec encrypts the GRE traffic.
10. The traffic travels protected through the ISP.
11. R2 receives the traffic, decrypts it, decapsulates it, and delivers it to PC-B.
12. The response from PC-B returns through the same process in the reverse direction.

## Connectivity tests

### R2 Interfaces

![R2 show ip interface brief](images/02-r2-show-ip-interface-brief.png)

R2 shows `up/up` on the WAN at `20.25.8.50`, the LAN at `192.168.84.1` and `Tunnel0` at `172.16.84.2`. The last address is R1’s next hop for LAN B.

#### Recognize a lookup at the privileged prompt

After the interface summary, IOS interprets `interface` as a hostname at the `#` prompt. Use `show interface tunnel0` to inspect the tunnel in this mode.

![Recognize a lookup at the privileged prompt](images/steps/recognize-a-lookup-at-the-privileged-prompt.png)

### Tunnel0 on R2

![R2 show interface tunnel0](images/03-r2-show-interface-tunnel0.png)

`Tunnel0` shows `up/up` with `GRE/IP`, source `20.25.8.50` and destination `20.25.8.46`. This R2 view identifies the GRE endpoints. To check for protected traffic, look for protocol `47` in the IPsec associations.

### Tunnel ping and route to LAN B

![R1 ping tunnel and route](images/04-r1-ping-tunnel-y-route-lan-b.png)

R1 sends five echoes from `172.16.84.1` to `172.16.84.2`. The sequence `.!!!!` and the summary `80 percent (4/5)` show that the first echo went unanswered. The capture does not establish why.

In the same console, `show ip route 192.168.84.0` identifies a static route to `192.168.84.0/24` via `172.16.84.2`. The preceding ping reaches the router. The test from PC-A checks the additional segment to PC-B.

### IKEv1 established

![R1 show crypto isakmp sa](images/05-r1-show-crypto-isakmp-sa.png)

R1 lists two IPv4 rows with the WAN addresses reversed. Both show `QM_IDLE` and `ACTIVE`. The rows describe IKEv1 associations and do not count GRE packets.

#### Compare the IKE entries on R2

`show crypto isakmp sa` lists connection IDs `1002` and `1001`. Both entries show `QM_IDLE` and `ACTIVE`.

![Compare the IKE entries on R2](images/steps/compare-the-ike-entries-on-r2.png)

### IPSec on R2

![R2 show crypto ipsec sa](images/06-r2-show-crypto-ipsec-sa.png)

On R2, `local ident` contains R2’s WAN address and `remote ident` contains R1’s. Both selectors show `47` in the `prot` field and `0` in `port`. The output records `4` encapsulations and `4` decapsulations.

### IPSec on R1

![R1 show crypto ipsec sa](images/07-r1-show-crypto-ipsec-sa.png)

R1 reverses the WAN addresses and also shows `4` for `encaps`, `encrypt`, `decaps` and `decrypt`. Both routers show zero send and receive errors in these views. These are association counters. Matching the tunnel ping total does not tie individual packets to that test.

#### Correct two pasted output lines

IOS rejects two selector fragments and marks each error with `^`. The last line shows the correct command, `show crypto ipsec sa`. The response to that new query is outside the capture.

![Correct two pasted output lines](images/steps/correct-two-pasted-output-lines.png)

### Ping from PC-A to PC-B

#### Diagnose the unreachable host on PC-A

`ping 192.168.84.10` returns `not reachable`. Running `show ip` reveals that PC-A still has `0.0.0.0/0` and gateway `0.0.0.0`.

![Diagnose the unreachable host on PC-A](images/steps/diagnose-the-unreachable-host-on-pc-a.png)

#### Move PC-A back to its own subnet

PC-A is first assigned LAN B’s host address and gateway. The second command, `ip 192.168.45.10/24 192.168.45.1`, returns the host to LAN A. VPCS confirms both values before `ping 192.168.84.10` is retried.

![Move PC-A back to its own subnet](images/steps/move-pc-a-back-to-its-own-subnet.png)

The next capture shows the replies after correcting PC-A.

![PC-A ping PC-B](images/08-pc-a-ping-pc-b.png)

PC-A receives sequences 1 through 5 from PC-B with `ttl=62`. This test spans both LANs.

### Ping from PC-B to PC-A

#### Give PC-B its LAN B address

On PC-B, use `ip 192.168.84.10/24 192.168.84.1`. The reverse test targets `192.168.45.10` on LAN A.

![Give PC-B its LAN B address](images/steps/give-pc-b-its-lan-b-address.png)

The next output belongs to the ping initiated by PC-B.

![PC-B ping PC-A](images/09-pc-b-ping-pc-a.png)

Four replies from PC-A are visible, from `icmp_seq=1` through `icmp_seq=4`, with `ttl=62`. The capture ends there. It confirms communication initiated from B but does not establish the outcome of a fifth request.

## Verification commands

The file ending in `Verification-Commands_P3.txt` groups commands by device. In each pair of tunnel and route checks, the first command is for R1 and the second for R2. The captures show R1’s test and route. The reverse commands are included for reference without equivalent output in these figures.

### Interface verification

```cisco
show ip interface brief
show interface tunnel0
```

### GRE tunnel verification

```cisco
ping 172.16.84.2 source 172.16.84.1
ping 172.16.84.1 source 172.16.84.2
```

### Route verification

```cisco
show ip route 192.168.84.0
show ip route 192.168.45.0
```

### IKEv1 verification

```cisco
show crypto isakmp sa
```

Negotiated state

```text
QM_IDLE ACTIVE
```

### IPSec verification

```cisco
show crypto ipsec sa
```

Traffic counters

```text
#pkts encaps
#pkts encrypt
#pkts decaps
#pkts decrypt
```

The GRE protocol `47` should also be observed, which represents GRE.

### Verification of connectivity between LANs

```bash
PC-A> ping 192.168.84.10
PC-B> ping 192.168.45.10
```

## Expected result

- `Tunnel0` is `up/up`.
- A ping between `172.16.84.1` and `172.16.84.2` succeeds.
- Routes to the remote LANs use the GRE tunnel.
- `show crypto isakmp sa` shows `QM_IDLE ACTIVE`.
- `show crypto ipsec sa` displays nonzero counters.
- The protected traffic is identified as GRE, protocol `47`.
- PC-A can ping PC-B.
- PC-B can ping PC-A.

## Result

PC-A and PC-B received replies in both directions. The route selected `Tunnel0`, the peer reached `QM_IDLE` and the IPsec selectors matched GRE protocol `47`.

### How to isolate a failure

- For `not reachable`, check [PC-A’s address and gateway](#diagnose-the-unreachable-host-on-pc-a) against its LAN before inspecting the routers.
- If the [GRE endpoint replies](#tunnel-ping-and-route-to-lan-b) but the remote host does not, check the destination LAN route and R2’s return next hop.
- If IKE is active and counters stay flat during a new test, compare [R2’s ACL](#reverse-the-gre-selector-on-r2) with the [IPsec selectors](#ipsec-on-r2). Check protocol `47`, the WAN addresses and the direction of traffic.

---

iClexi · [MIT License](LICENSE)
