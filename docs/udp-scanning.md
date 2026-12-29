
# UDP Scanning

## Objective
To understand UDP port scanning and analyse UDP communication using Nmap and Wireshark.

## Lab Environment
- Attacker: Kali Linux
- Target: Metasploitable 2
- Target IP: 192.168.50.20
- Network: VirtualBox Internal Network

## Tool Used
- Nmap
- Wireshark
- Kali Linux

## Practical Activities

### 1. UDP Scanning

Explored UDP scanning using Nmap.

Command:
```bash
sudo nmap -sU 192.168.50.20
```

### 2. UDP Port States

Studied common UDP scan results:

- Open: A UDP application is responding.
- Closed: The target returns an ICMP port unreachable response.
- Open|Filtered: Nmap cannot determine whether the port is open or filtered.

### 3. Packet Analysis

Used Wireshark to explore UDP scanning traffic.

Examined:
- UDP packets
- Source and destination ports
- ICMP responses
- Differences between TCP and UDP communication

## TCP vs UDP

| TCP | UDP |
|---|---|
| Connection-oriented | Connectionless |
| Uses a handshake | No TCP-style handshake |
| Reliable delivery mechanisms | No built-in delivery guarantee |
| Uses SYN, ACK and other flags | Uses UDP datagrams |

## Learning Outcomes

- Understanding UDP scanning.
- Learning UDP port states.
- Identifying UDP and ICMP traffic.
- Understanding differences between TCP and UDP.

## Security Disclaimer

All scanning was conducted within an isolated and authorised VirtualBox lab environment.
