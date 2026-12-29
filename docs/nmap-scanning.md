
# Nmap Network Scanning

## Objective
To understand network discovery, port scanning and TCP connection behaviour using Nmap in an isolated virtual lab.

## Lab Environment

- Attacker: Kali Linux
- Target: Metasploitable 2
- Target IP: 192.168.50.20
- Network: VirtualBox Internal Network

## Activities Performed

### 1. Host Discovery
Practised identifying active hosts within the isolated lab network.

### 2. TCP Connect Scan
Used Nmap TCP connect scanning to examine available TCP ports.

Command:
```bash
nmap -sT 192.168.50.20
```

### 3. Disable DNS Resolution
Used the `-n` option to disable DNS resolution during scanning.

Command:
```bash
nmap -n 192.168.50.20
```

### 4. Port State Analysis

Explored common Nmap port states:

- Open: An application is accepting connections.
- Closed: The port is reachable but no application is listening.
- Filtered: Nmap cannot determine whether the port is open because of filtering.

## Wireshark Observation

During TCP Connect scanning, observed:

1. SYN packet
2. SYN-ACK response
3. ACK packet

This demonstrated the TCP three-way handshake.

Also observed TCP RST packets when connections were refused or reset.

## Learning Outcomes

- Basic Nmap scanning techniques.
- Understanding TCP port states.
- TCP three-way handshake behaviour.
- Relationship between Nmap scanning and Wireshark packet analysis.

## Environment Disclaimer

All scanning was performed against the intentionally vulnerable Metasploitable 2 machine inside an isolated VirtualBox Internal Network.
