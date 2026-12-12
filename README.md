# Project 2: ARP Request & Reply – Capture and Analysis

![Kali Linux](https://img.shields.io/badge/Kali-Linux-blue) ![Wireshark](https://img.shields.io/badge/Tool-Wireshark-1679A7) ![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## Objective
Capture and analyse ARP (Address Resolution Protocol) traffic between two machines on the same network, to understand how a device finds the MAC address that belongs to an IP address, and why ARP is a security concern.

## Lab Environment

| Item | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Machine A | Kali Linux, IP `10.0.0.3`, MAC `08:00:27:5a:87:bc` |
| Machine B | Kali Linux (clone), IP `10.0.0.5`, MAC `08:00:27:2b:8c:92` |
| Network | VirtualBox NAT Network, `10.0.0.0/24`, gateway `10.0.0.1` |
| Tools | Wireshark, `ping`, `arping`, `ip neigh` |

Machine B is a full clone of Kali created with new MAC addresses, so both hosts have unique hardware addresses on the same network.

## Methodology

### 1. Record IP and MAC addresses
Machine A:
```
$ ip a
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 08:00:27:5a:87:bc brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.3/24 ...
```

Machine B:
```
$ ip a
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 08:00:27:2b:8c:92 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.5/24 ...
```

### 2. Confirm connectivity
```
$ ping -c 4 10.0.0.5
64 bytes from 10.0.0.5: icmp_seq=1 ttl=64 time=3.08 ms
64 bytes from 10.0.0.5: icmp_seq=2 ttl=64 time=5.96 ms
64 bytes from 10.0.0.5: icmp_seq=3 ttl=64 time=2.55 ms
64 bytes from 10.0.0.5: icmp_seq=4 ttl=64 time=2.79 ms

4 packets transmitted, 4 received, 0% packet loss
```

### 3. Clear the ARP cache
```
$ sudo ip neigh flush all
$ ip neigh
(no entry for 10.0.0.5)
```

### 4. Capture in Wireshark
Started Wireshark on Machine A (`sudo wireshark`, interface `eth0`) with the display filter `arp`, then generated traffic:
```
$ ping -c 4 10.0.0.5
```

### 5. Inspect the ARP cache afterwards
```
$ ip neigh
10.0.0.5 dev eth0 lladdr 08:00:27:2b:8c:92 STALE
```

### 6. Bonus: pure ARP traffic with arping
```
$ sudo arping -c 3 10.0.0.5
ARPING 10.0.0.5
60 bytes from 08:00:27:2b:8c:92 (10.0.0.5): index=0 time=2.429 msec
60 bytes from 08:00:27:2b:8c:92 (10.0.0.5): index=1 time=2.850 msec
60 bytes from 08:00:27:2b:8c:92 (10.0.0.5): index=2 time=2.649 msec

3 packets transmitted, 3 packets received, 0% unanswered
```

## Findings

### ARP exchange triggered by ping

| No. | Packet | Info |
|---|---|---|
| 1 | ARP request (broadcast) | Who has 10.0.0.5? Tell 10.0.0.3 |
| 2 | ARP reply (unicast) | 10.0.0.5 is at 08:00:27:2b:8c:92 |
| 11 | ARP request | Who has 10.0.0.3? Tell 10.0.0.5 |
| 12 | ARP reply | 10.0.0.3 is at 08:00:27:5a:87:bc |

Packets 11 and 12 show Machine B re-checking Machine A's MAC address a few seconds after the first exchange.

### ARP request (packet 1)
- Destination MAC: `ff:ff:ff:ff:ff:ff` (broadcast)
- Opcode: 1 (request)
- Sender: `08:00:27:5a:87:bc` / `10.0.0.3`
- Target MAC: `00:00:00:00:00:00` (unknown, this is what is being asked)
- Target IP: `10.0.0.5`

### ARP reply (packet 2)

| Field | Value |
|---|---|
| Hardware type | Ethernet (1) |
| Protocol type | IPv4 (0x0800) |
| Hardware size / Protocol size | 6 / 4 |
| Opcode | 2 (reply) |
| Sender MAC / IP | 08:00:27:2b:8c:92 / 10.0.0.5 |
| Target MAC / IP | 08:00:27:5a:87:bc / 10.0.0.3 |

### Verification
The MAC address for `10.0.0.5` was identical in three places: the Wireshark ARP reply, the ARP cache (`ip neigh`), and Machine B's own interface (`ip a`).

The cache entry showed `STALE`, which is normal: it means the mapping was learned earlier and has not been recently confirmed. Linux re-verifies it with a unicast ARP request the next time it is used.

### arping result
`arping` produced three request/reply pairs and no ICMP packets, because it works at the ARP layer and does not use IP.

### Other traffic in the capture
- ICMPv6 Router Solicitation: normal IPv6 background traffic.
- DHCP request/ACK and an ARP exchange with `10.0.0.2`: Machine A renewing its lease with the VirtualBox DHCP server.

## Analysis

- **Why is the request a broadcast?** The sender knows the target's IP but not its MAC, so it asks every device on the local network.
- **Why is the reply unicast?** The request already contained the sender's MAC address, so the target can reply directly.
- **Order of events:** The ICMP echo requests only started after ARP resolved the MAC. Local delivery is not possible without it.

## Security Note

ARP has **no authentication**. Any device on the local network can send an ARP reply, and most systems will accept it and update their cache. This makes several attacks possible:

- **ARP spoofing / poisoning:** an attacker links their own MAC to another device's IP.
- **Man-in-the-middle:** traffic meant for a victim or the gateway is redirected through the attacker.
- **Denial of service:** traffic is directed to a MAC address that does not exist.

**Defences**
- Dynamic ARP Inspection (DAI) with DHCP snooping on managed switches
- Port security on switches
- Static ARP entries for critical hosts such as the gateway
- Monitoring tools such as `arpwatch`
- Network segmentation (VLANs) and encrypted protocols such as HTTPS and SSH

## Troubleshooting Notes
- **"Network is unreachable" on Kali:** the VM had no IPv4 address after the DHCP lease lapsed. Fixed by assigning a static address with `ip addr add` and `ip route add`.
- **`dhclient` not found:** current Kali uses NetworkManager, so `nmcli` was used instead.
- **`arp -d` failed on Windows ("requires elevation"):** the Command Prompt needed to be run as Administrator.
- **Windows VM sign-in problem:** replaced the target machine with a cloned Kali VM. The ARP analysis is the same for any two hosts on one network.

## Evidence

Add the images you have to a `screenshots/` folder and delete any line you don't use.

![ARP request and reply list](screenshots/01-arp-filter-list.png)
![Packet 1 - ARP request expanded](screenshots/02-arp-request-expanded.png)
![Packet 2 - ARP reply expanded](screenshots/03-arp-reply-expanded.png)
![arping capture](screenshots/04-arping-capture.png)

Capture files: `arp-capture.pcapng`, `arp-arping-capture.pcapng`

## Conclusion
The capture showed the full ARP process: an empty cache, a broadcast request, a unicast reply, a populated cache, and normal IP traffic afterwards. The MAC address matched across Wireshark, the ARP cache and the target interface. The exercise also showed why ARP's lack of authentication is a weakness on local networks.

## Skills Demonstrated
Wireshark packet analysis, ARP and Ethernet fundamentals, Linux networking commands, VirtualBox lab setup and troubleshooting, network security awareness.
