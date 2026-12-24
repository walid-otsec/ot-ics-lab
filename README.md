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

| Case | Focus | Report |
|---|---|---|
| 01 — S7Comm | Blind analysis of an industrial PCAP; 246,137 packets | [Read investigation](investigations/s7comm-investigation.md) |
| 02 — Modbus/TCP | Control-signal monitoring and simulated production interruption | [Read investigation](investigations/modbus-investigation.md) |

## Scope

All experiments are performed in an isolated, authorized lab or against publicly released training datasets. This repository documents my ongoing transition from industrial maintenance and control systems to OT/ICS cybersecurity.


