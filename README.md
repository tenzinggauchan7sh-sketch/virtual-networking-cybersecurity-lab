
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


## Project Documentation

Explore the practical work and lab configuration:

| Documentation | Description |
|---|---|
| [Lab Setup](docs/lab-setup.md) | Virtual machines and network configuration |
| [Nmap Scanning](docs/nmap-scanning.md) | Network discovery and TCP scanning |
| [Wireshark Analysis](docs/wireshark-analysis.md) | Packet capture and TCP analysis |
| [UDP Scanning](docs/udp-scanning.md) | UDP scanning and protocol behaviour |

## Project Structure

```text
virtual-networking-cybersecurity-lab/
│
├── README.md
└── docs/
    ├── lab-setup.md
    ├── nmap-scanning.md
    ├── wireshark-analysis.md
    └── udp-scanning.md
```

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
