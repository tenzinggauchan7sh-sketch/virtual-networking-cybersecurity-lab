
# Wireshark Packet Analysis

## Objective
To capture and analyse network packets generated during Nmap scanning and understand how network protocols communicate.

## Tools Used
- Wireshark
- Kali Linux
- Metasploitable 2
- Nmap

## Activities Performed

### 1. Packet Capture
Captured network traffic between Kali Linux and Metasploitable 2 using Wireshark.

### 2. TCP Three-Way Handshake

Observed the TCP connection establishment process:

1. SYN – Client requests a connection.
2. SYN-ACK – Server acknowledges the request.
3. ACK – Client confirms the connection.

### 3. TCP Connection Reset

Observed TCP RST packets during connection testing.

A TCP RST packet is used to reset or reject a TCP connection.

### 4. FTP Traffic Analysis

Used Wireshark's Follow TCP Stream feature to inspect FTP communication.

Observed FTP commands exchanged between the client and server.

### 5. Protocol Analysis

Explored:
- TCP communication
- Packet source and destination
- Port numbers
- TCP flags
- Connection establishment and termination

## Learning Outcomes

- Understanding packet capture and filtering.
- Identifying TCP flags.
- Understanding TCP connection establishment.
- Inspecting FTP communication.
- Analysing network traffic using Wireshark.

## Lab Environment

All packet captures and analysis were performed within an isolated VirtualBox Internal Network.
