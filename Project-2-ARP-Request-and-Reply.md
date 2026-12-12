# Project 2: ARP Request & Reply – Capture and Analysis

## Objective
Capture and analyse ARP (Address Resolution Protocol) traffic between two machines on the same network to understand how a device finds the MAC address that belongs to an IP address, and to see why ARP is a security concern.

## Lab Environment

| Item | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Machine A | Kali Linux, IP `10.0.0.3`, MAC `08:00:27:5a:87:bc` |
| Machine B | Kali Linux (clone), IP `10.0.0.5`, MAC `08:00:27:2b:8c:92` |
| Network | VirtualBox NAT Network, `10.0.0.0/24`, gateway `10.0.0.1` |
| Tools | Wireshark, `ping`, `arping`, `ip neigh` |

> Note: A second Kali VM was cloned (with new MAC addresses generated) to act as the target. The capture and analysis are the same as with any two hosts on one network.

## Steps Performed

1. **Recorded the IP and MAC address of both machines** with `ip a`.
2. **Confirmed connectivity** from Machine A: `ping -c 4 10.0.0.5` (4 sent, 4 received, 0% loss).
3. **Cleared the ARP cache** on both machines so the exchange had to happen again:
   ```
   sudo ip neigh flush all
   ip neigh
   ```
   The cache was empty before the test.
4. **Started Wireshark** on Machine A (`sudo wireshark`, interface `eth0`) with the display filter `arp`.
5. **Generated ARP traffic** with an ICMP ping:
   ```
   ping -c 4 10.0.0.5
   ```
6. **Stopped the capture**, inspected the ARP request and reply packets, and saved the capture file.
7. **Checked the ARP cache** again with `ip neigh`.
8. **Bonus:** Sent pure ARP requests with `arping` while capturing:
   ```
   sudo arping -c 3 10.0.0.5
   ```

## Findings

### 1. ARP exchange triggered by ping

| No. | Packet | Info |
|---|---|---|
| 1 | ARP request (broadcast) | Who has 10.0.0.5? Tell 10.0.0.3 |
| 2 | ARP reply (unicast) | 10.0.0.5 is at 08:00:27:2b:8c:92 |
| 11 | ARP request | Who has 10.0.0.3? Tell 10.0.0.5 |
| 12 | ARP reply | 10.0.0.3 is at 08:00:27:5a:87:bc |

Packets 11 and 12 are Machine B confirming Machine A's MAC address a few seconds after the first exchange.

### 2. ARP request fields (packet 1)
- Destination MAC: `ff:ff:ff:ff:ff:ff` (broadcast)
- Opcode: 1 (request)
- Sender: `08:00:27:5a:87:bc` / `10.0.0.3`
- Target MAC: `00:00:00:00:00:00` (unknown, which is what is being asked)
- Target IP: `10.0.0.5`

### 3. ARP reply fields (packet 2)

| Field | Value |
|---|---|
| Hardware type | Ethernet (1) |
| Protocol type | IPv4 (0x0800) |
| Hardware size / Protocol size | 6 / 4 |
| Opcode | 2 (reply) |
| Sender MAC | 08:00:27:2b:8c:92 |
| Sender IP | 10.0.0.5 |
| Target MAC | 08:00:27:5a:87:bc |
| Target IP | 10.0.0.3 |

### 4. ARP cache before and after
- **Before:** `ip neigh` returned no entry for `10.0.0.5`.
- **After:** `10.0.0.5 dev eth0 lladdr 08:00:27:2b:8c:92 STALE`

The MAC in the cache, the MAC in the Wireshark reply, and the MAC shown by `ip a` on Machine B all matched (`08:00:27:2b:8c:92`).

`STALE` is normal. It means the entry has not been recently confirmed, so Linux re-verifies it with a unicast ARP request the next time it is used.

### 5. arping test
`arping -c 3 10.0.0.5` sent 3 ARP requests and received 3 replies from `08:00:27:2b:8c:92` (0% unanswered, average about 2.6 ms). Wireshark showed three request/reply pairs and no ICMP packets, because `arping` works at the ARP layer and does not use IP.

### 6. Other traffic seen
- ICMPv6 Router Solicitation: normal IPv6 background traffic.
- DHCP request/ACK and an ARP exchange with `10.0.0.2`: Machine A renewing its lease with the VirtualBox DHCP server.

## Analysis

- **Why is the request a broadcast?** The sender knows the target's IP but not its MAC, so it asks every device on the local network.
- **Why is the reply unicast?** The request contained the sender's MAC address, so the replying device can answer directly without a broadcast.
- **Order of events:** The ICMP echo requests only started after ARP resolved the MAC address. Layer 2 delivery cannot happen without it.

## Security Note

ARP has **no authentication**. Any device on the local network can send an ARP reply, and most systems will accept it and update their cache. This makes these attacks possible:

- **ARP spoofing / poisoning:** an attacker sends fake replies to link their MAC to another device's IP.
- **Man-in-the-middle:** traffic meant for the victim or the gateway is redirected through the attacker.
- **Denial of service:** traffic is sent to a MAC that does not exist.

**Defences:**
- Dynamic ARP Inspection (DAI) with DHCP snooping on managed switches
- Port security on switches
- Static ARP entries for critical hosts such as the gateway
- Monitoring tools such as `arpwatch`
- Network segmentation (VLANs) and encrypted protocols such as HTTPS and SSH

## Conclusion
The capture showed the full ARP process: an empty cache, a broadcast request, a unicast reply, a populated cache, and normal IP communication afterwards. The MAC address matched across Wireshark, the ARP cache, and the target's own interface. The exercise also showed why ARP's lack of authentication is a weakness on local networks.

## Evidence

Add your screenshots here:

- [ ] `ip a` on both machines (IP and MAC)
- [ ] Empty `ip neigh` before the test
- [ ] Wireshark: filtered ARP list (request and reply)
- [ ] Wireshark: packet 1 expanded (Ethernet II destination `ff:ff:ff:ff:ff:ff`, ARP opcode 1)
- [ ] Wireshark: packet 2 expanded (ARP opcode 2)
- [ ] `ip neigh` after the ping
- [ ] `arping` terminal output
- [ ] Wireshark: arping capture
- [ ] Capture file(s): `arp-capture.pcapng`, `arp-arping-capture.pcapng`

## Skills Demonstrated
Wireshark packet analysis, ARP and Ethernet fundamentals, Linux networking commands, VirtualBox lab setup and troubleshooting, network security awareness.
