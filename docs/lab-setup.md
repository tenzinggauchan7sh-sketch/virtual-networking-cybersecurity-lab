
# Lab Setup and Configuration

## Objective
To establish an isolated virtual networking environment for practising network scanning and packet analysis.

## Virtualisation Platform
Oracle VirtualBox

## Virtual Machines

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker / Testing Machine | 192.168.50.10 |
| Metasploitable 2 | Target Machine | 192.168.50.20 |

## Network Configuration
- Network Type: Internal Network
- Network Address: 192.168.50.0/24
- Kali Linux: 192.168.50.10/24
- Metasploitable 2: 192.168.50.20/24

## Purpose
The isolated environment is used to practise:
- Nmap network scanning
- TCP and UDP analysis
- Wireshark packet capture
- Network protocol analysis

## Security Considerations
All testing is performed within an isolated virtual lab environment.
