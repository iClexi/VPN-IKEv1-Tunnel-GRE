<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">GRE over IPsec with IKEv1</h1>

[Video](https://youtu.be/opI3pn_s4aI) · [Technical report (PDF)](docs/technical-report.en.pdf) · [Device configurations](scripts/)

R1 and R2 route both LANs through a GRE tunnel in GNS3. The WAN access lists match GRE protocol `47` between the two public endpoints. IKEv1 negotiates the security associations and IPsec protects the encapsulated packets.

## GNS3 topology

```text
PC-A --- SW1 --- R1 --- ISP --- R2 --- SW2 --- PC-B
```

![General topology](images/MichaelRobles_2025-0845_01-Topologia-General-VPN-IKEv1-Tunnel-GRE_P3.png)

## Concepts used

### VPN

A VPN, or virtual private network, allows establishing secure communication between two points through a network that is not necessarily reliable. In this lab, the intermediate network is represented by the ISP router.

The VPN allows LAN A and LAN B to communicate as if they were connected privately, even though the traffic traverses an intermediate network.

### Site-to-Site VPN

A Site-to-Site VPN connects entire networks together. In this case, it is not connecting a single remote client, but two complete LANs:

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

GRE allows transporting traffic between remote networks using a route to the tunnel. However, GRE does not encrypt the traffic. That is why it is protected by IPSec.

### IPSec

IPSec is the set of protocols responsible for protecting IP traffic through encryption, authentication, and integrity.

In this environment, IPSec does not directly protect an ACL between LAN A and LAN B. In this case, IPSec protects the GRE traffic between the WAN IPs of the routers:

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

A successful negotiation produces this state.

```text
QM_IDLE ACTIVE
```

## How the three tunnel designs differ

### VPN Policy-Based

In the Policy-Based VPN, the protected traffic is selected directly with an ACL between the LANs. That ACL is tied to a crypto map, and the crypto map is applied on the WAN interface.

```text
Policy-Based = inter-LAN ACL + Crypto Map
```

In this mode, `Tunnel0` is not used. The traffic is encrypted if it matches the interesting traffic ACL.

### VPN Route-Based

In the Route-Based VPN, a virtual interface type VTI is created. IPSec is applied directly to the tunnel through an IPSec profile, and static routes send the traffic toward the remote network through that interface.

```text
Route-Based = Tunnel0 VTI + IPSec Profile + routes
```

In this mode, GRE is not used. The tunnel is already IPSec directly.

### VPN with GRE Tunnel

In this environment, a `Tunnel0` interface is used, but the tunnel is GRE. The traffic enters the tunnel through routes, and then IPSec protects that GRE traffic between the WANs.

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

This is different from the Policy-Based VPN. In the Policy-Based VPN, the ACL directly protected the traffic between LAN A and LAN B. In this VPN, the ACL protects GRE between the WANs. Within that GRE travels the actual traffic of the LANs.

## Configuration

### Basic configuration of R1

First, the router's name was configured and automatic DNS lookup was disabled:

```cisco
hostname R1-IKEv1-GRE-Tunnel
no ip domain-lookup
```

The `hostname` command identifies the router within the lab. The command `no ip domain-lookup` prevents the router from attempting to resolve a command written incorrectly as a domain.

### Configuration of the WAN interface of R1

The WAN interface of R1 connects to the ISP:

```cisco
interface GigabitEthernet0/0
 description WAN-TO-ISP-G0/0
 ip address 20.25.8.46 255.255.255.252
 no shutdown
```

This interface uses the IP `20.25.8.46/30`. That address is important because it functions as the real source of the GRE tunnel and as the local endpoint for IPSec.

### Configuration of the LAN interface of R1

The LAN interface of R1 connects to SW1 and functions as the gateway of PC-A:

```cisco
interface GigabitEthernet0/1
 description LAN-A-TO-SW1-G0/0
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
 description GRE-TUNNEL-TO-R2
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

Set `172.16.84.1/30` and `tunnel destination 20.25.8.50`. The route for `192.168.84.0/24` uses `172.16.84.2` as the next hop.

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
 description IPSEC-PROTECTING-GRE-TO-R2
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

Under `MAP-IKEV1-GRE`, select the peer and transform set, then reference ACL `120`. Apply the map to `GigabitEthernet0/0` and save.

![Attach the crypto map to R1](images/steps/attach-the-crypto-map-to-r1.png)

## Device configuration files

### R1-IKEv1-GRE-Tunnel.cfg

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

### R2-IKEv1-GRE-Tunnel.cfg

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

### ISP.cfg

The ISP only has addressing on its interfaces:

```text
20.25.8.45/30 to R1
20.25.8.49/30 to R2
```

No has configured IKEv1, IPSec, or GRE. Its function is to simulate the intermediate network.

#### Activate the ISP transit links

The two `/30` links terminate on `20.25.8.45` and `20.25.8.49`. Use `no shutdown` on each interface.

![Activate the ISP transit links](images/steps/activate-the-isp-transit-links.png)

### SW1.cfg and SW2.cfg

SW1 contains VLAN 10 for LAN A. SW2 contains VLAN 20 for LAN B. Both switches operate as access switches.

#### Assign VLAN 10 to SW1

Put the router and workstation interfaces in `LAN_A`. Enable PortFast on the port facing PC-A.

![Assign VLAN 10 to SW1](images/steps/assign-vlan-10-to-sw1.png)

#### Assign VLAN 20 to SW2

On SW2, set both access ports to VLAN `20`. The descriptions distinguish the R2 link from the PC-B link.

![Assign VLAN 20 to SW2](images/steps/assign-vlan-20-to-sw2.png)

### PC-A.cfg and PC-B.cfg

PC-A uses the IP `192.168.45.10/24` with gateway `192.168.45.1`.

PC-B uses the IP `192.168.84.10/24` with gateway `192.168.84.1`.

These PCs are used to validate communication between both LANs.

## Packet flow

The general operation is as follows:

1. PC-A attempts to communicate with PC-B.
2. The traffic arrives at R1.
3. R1 checks its routing table.
4. R1 finds that LAN B `192.168.84.0/24` is reachable via `172.16.84.2`.
5. The traffic enters the GRE tunnel.
6. GRE encapsulates the original traffic.
7. IPSec identifies the GRE traffic between `20.25.8.46` and `20.25.8.50`.
8. IKEv1 negotiates security between R1 and R2.
9. IPSec encrypts the GRE traffic.
10. The traffic travels protected through the ISP.
11. R2 receives the traffic, decrypts it, decapsulates it, and delivers it to PC-B.
12. The response from PC-B returns through the same process in the reverse direction.

## Connectivity tests

### R2 Interfaces

![R2 show ip interface brief](images/MichaelRobles_2025-0845_02-R2-Show-IP-Interface-Brief_P3.png)

R2 has the WAN interface `20.25.8.50` active, the LAN interface `192.168.84.1`, and the interface `Tunnel0` with the IP `172.16.84.2`.

#### Recognize a lookup at the privileged prompt

After the interface summary, IOS interprets `interface` as a hostname at the `#` prompt. Use `show interface tunnel0` to inspect the tunnel in this mode.

![Recognize a lookup at the privileged prompt](images/steps/recognize-a-lookup-at-the-privileged-prompt.png)

### Tunnel0 on R2

![R2 show interface tunnel0](images/MichaelRobles_2025-0845_03-R2-Show-Interface-Tunnel0_P3.png)

The output confirms that `Tunnel0` is in the state `up/up`, using GRE/IP as the tunnel protocol. The tunnel source is `20.25.8.50` and the destination is `20.25.8.46`.

### Ping of the tunnel and route to LAN B

![R1 ping tunnel and route](images/MichaelRobles_2025-0845_04-R1-Ping-Tunnel-y-Route-LAN-B_P3.png)

The ping test to `172.16.84.2` confirms connectivity between the ends of the GRE tunnel. The route to `192.168.84.0/24` shows that R1 sends LAN B traffic through the tunnel.

The first ICMP echo timed out and the next four succeeded. IOS reports `80 percent (4/5)`. The route to `192.168.84.0/24` points to `172.16.84.2` through GRE.

### IKEv1 established

![R1 show crypto isakmp sa](images/MichaelRobles_2025-0845_05-R1-Show-Crypto-ISAKMP-SA_P3.png)

The state `QM_IDLE ACTIVE` confirms that IKEv1 negotiated correctly between R1 and R2.

#### Compare the IKE entries on R2

`show crypto isakmp sa` lists connection IDs `1002` and `1001`. Both entries show `QM_IDLE` and `ACTIVE`.

![Compare the IKE entries on R2](images/steps/compare-the-ike-entries-on-r2.png)

### IPSec on R2

![R2 show crypto ipsec sa](images/MichaelRobles_2025-0845_06-R2-Show-Crypto-IPSec-SA_P3.png)

On R2, active IPSec counters are observed. It is also evident that the protected traffic uses protocol `47`, corresponding to GRE.

### IPSec on R1

![R1 show crypto ipsec sa](images/MichaelRobles_2025-0845_07-R1-Show-Crypto-IPSec-SA_P3.png)

On R1, encapsulation, encryption, decapsulation, and decryption counters are also observed. This confirms that IPSec is protecting the GRE traffic.

#### Correct two pasted output lines

IOS rejects text copied from the selector columns and marks the error with `^`. Enter the command `show crypto ipsec sa` to retrieve the counters again.

![Correct two pasted output lines](images/steps/correct-two-pasted-output-lines.png)

### Ping from PC-A to PC-B

#### Diagnose the unreachable host on PC-A

`ping 192.168.84.10` returns `not reachable`. Running `show ip` reveals that PC-A still has `0.0.0.0/0` and gateway `0.0.0.0`.

![Diagnose the unreachable host on PC-A](images/steps/diagnose-the-unreachable-host-on-pc-a.png)

#### Move PC-A back to its own subnet

PC-A first receives the address meant for PC-B. Correct it with `ip 192.168.45.10/24 192.168.45.1`, then retry `ping 192.168.84.10`.

![Move PC-A back to its own subnet](images/steps/move-pc-a-back-to-its-own-subnet.png)

![PC-A ping PC-B](images/MichaelRobles_2025-0845_08-PC-A-Ping-PC-B_P3.png)

The test confirms connectivity from LAN A to LAN B.

### Ping from PC-B to PC-A

#### Give PC-B its LAN B address

On PC-B, use `ip 192.168.84.10/24 192.168.84.1`. The reverse test targets `192.168.45.10` on LAN A.

![Give PC-B its LAN B address](images/steps/give-pc-b-its-lan-b-address.png)

![PC-B ping PC-A](images/MichaelRobles_2025-0845_09-PC-B-Ping-PC-A_P3.png)

The test confirms connectivity in the opposite direction, from LAN B to LAN A.

## Verification commands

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

## Result

PC-A and PC-B received replies in both directions. The route selected `Tunnel0`, the peer reached `QM_IDLE` and the IPsec selectors matched GRE protocol `47`.

---

Michael Robles · [MIT License](LICENSE)
