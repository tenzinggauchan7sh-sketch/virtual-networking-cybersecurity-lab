
# Virtual Networking & Cybersecurity Lab

## Overview
A hands-on virtual networking and cybersecurity lab built using Oracle VirtualBox. This project explores network discovery, port scanning, packet capture and network traffic analysis in an isolated lab environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Attacker Machine | Kali Linux |
| Target Machine | Metasploitable 2 |
| Network Type | Internal Network |
| Kali Linux IP | 192.168.50.10/24 |
| Metasploitable IP | 192.168.50.20/24 |

## Tools Used
- Nmap – Network discovery and port scanning
- Wireshark – Packet capture and traffic analysis
- VirtualBox – Virtual machine management
- Kali Linux – Security testing environment
- Metasploitable 2 – Intentionally vulnerable lab target

## Practical Activities

### 1. Virtual Network Configuration
- Configured Kali Linux and Metasploitable 2.
- Established an isolated Internal Network.
- Assigned static IPv4 addresses.

### 2. Network Discovery and Scanning
- Practised host discovery.
- Explored Nmap scanning techniques.
- Examined TCP port states.

### 3. Packet Capture and Analysis
- Captured network traffic using Wireshark.
- Examined TCP three-way handshake (SYN, SYN-ACK, ACK).
- Observed TCP connection termination and reset packets.
- Inspected FTP communication using Follow TCP Stream.

### 4. UDP Scanning
- Practised UDP scanning using Nmap.
- Explored UDP traffic and packet behaviour.

## Learning Outcomes
- Understanding of TCP/IP communication.
- Practical experience with Nmap.
- Basic packet analysis using Wireshark.
- Understanding of TCP and UDP behaviour.
- Experience configuring isolated virtual lab environments.

## Disclaimer
This project was conducted in an isolated, authorised virtual lab environment for educational purposes. Scanning was limited to the intentionally vulnerable Metasploitable 2 virtual machine.

## Author
Tenzing Gauchan

BSc (Hons) Computer Networking & IT Security
