![OT/ICS Lab](banner.png)

# OT-ICS-Lab

A personal industrial cybersecurity lab focused on OT/ICS network monitoring, security assessment, and incident investigation.

## Lab Setup

The lab combines industrial hardware and simulation:

- Siemens S7-200 PLC connected via RS-485
- Kinco touch-screen HMI with Ethernet connectivity
- Encoder and pressure switch
- Factory I/O and OpenPLC
- Managed network switch
- Local DNS and web servers
- Kali Linux and Ubuntu

## Tools

Wireshark, TShark, Nmap, Zeek, Suricata, and UFW.

## Investigations

### Case 01 — S7Comm Traffic Analysis

Conducted an independent, blind analysis of a publicly available industrial network capture containing 246,137 packets.

- Identified the industrial communication protocol and endpoint roles.
- Verified 23,709 unique read requests and 23 unique write requests.
- Correlated requests with their responses.
- Distinguished observed protocol activity from evidence of a security incident.

Source: [4SICS training capture — Netresec](https://www.netresec.com/?page=PCAP4SICS), published with permission from CS3Sthlm.

## Scope

All experiments are performed in an isolated, authorized lab or against publicly released training datasets. This repository documents my ongoing transition from industrial maintenance and control systems to OT/ICS cybersecurity.

### Case 02 — Modbus/TCP Control and Security Investigation

Conducted a practical Modbus/TCP security exercise using an isolated production-line simulation with Factory I/O and OpenPLC.

- Tested Modbus coil read and write operations within the controlled lab.
- Observed how changes in coil states affected the simulated production line.
- Captured and analyzed Modbus/TCP traffic using Wireshark.
- Correlated write requests, PLC responses, and changes in production-line behavior.
- Documented the incident timeline, operational impact, and recommended security controls.

All experiments were conducted in an isolated, authorized training environment.
