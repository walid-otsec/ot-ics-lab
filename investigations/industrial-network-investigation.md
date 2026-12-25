# Case 03: Industrial Network Investigation with Wireshark, Zeek and Suricata

**Analyst:** Walid Ali (walid-otsec)  
**Analysis date:** 25 December 2026  
**Scope:** Offline, read-only analysis of a public industrial training capture.

## Executive summary

I investigated a 1,253,100-frame industrial packet capture using three complementary tools: Wireshark for packet-level evidence, Zeek for connection and protocol logs, and Suricata for signature-based detection. I identified recurring S7Comm traffic, successful protocol-level writes, diagnostic and device-identification requests across multiple industrial endpoints, and HTTP requests consistent with network discovery using Nmap.

The evidence strongly supports reconnaissance-like activity from one host. A separate host exhibited repetitive TCP connections to an S7 endpoint, predominantly without application payload. Authorization, intent, and physical process impact cannot be established from network evidence alone.

## Evidence and integrity

| Property | Value |
|---|---|
| Capture | 4SICS-GeekLounge-151021.pcap |
| Public source | [Netresec 4SICS PCAPs](https://www.netresec.com/?page=PCAP4SICS) |
| Captured frames | 1,253,100 |
| File size | 139,998,821 bytes |
| Capture period (UTC) | 20 Oct 2015 22:10:32 to 21 Oct 2015 22:10:34 |
| SHA-256 | `7365b0ea475b76bf79b207fd8f83baa45e4449aead5da6a9214bbcffbc5fa7de` |

The SHA-256 digest matched before offline analysis in Kali Linux. The original capture was preserved. No traffic was transmitted, replayed onto a network, or sent to a real controller. All addresses below refer to the published training capture, not a live facility.

## 1. Wireshark: S7Comm analysis

I first separated TCP/102 traffic by S7Comm function and matched request and response messages by connection, function and PDU reference.

| Function | Observed messages after duplicate suppression |
|---|---:|
| Read Var (0x04) | 172,677 |
| Write Var (0x05) | 96 |
| Setup Communication (0xF0) | 32 |

The totals were independently cross-checked against the raw capture by suppressing repeated S7 PDUs with matching endpoints, TCP sequence offset and PDU bytes. This is a conservative offline count of complete parsed messages, not a full TCP reassembly. It reconciled with the Wireshark observations. A TCP frame can contain more than one S7 message; these categories are not mutually exclusive frame counts.

Read Var observations: 172,649 messages between 10.10.10.20 and 10.10.10.10; 4 between 10.10.10.30 and 10.10.10.10; and 24 between 192.168.1.10 and 10.10.10.10. A sampled read (PDU 453) returned five successful bit items.

Write Var: 36 requests from 10.10.10.30 and 12 requests from 192.168.1.10, directed to 10.10.10.10. The independent check identified 48 write responses with return code 0xFF (success). This demonstrates protocol-level acceptance, not authorization or physical process impact.

### Multiple messages in one frame

Frame **248952** (192.168.1.10 to 10.10.10.10, TCP/102) contained three S7 messages. An independent review recovered the distinct responses:

| PDU reference | Request | Response frame | Result |
|---:|---|---:|---|
| 2048 | Setup Communication | 248959 | Matching setup response; negotiated PDU length 240 |
| 511 | Read Var, 2 items | 248961 | Both items returned 0x03 (object access not allowed) |
| 518 | Write Var, 1 bit | 248965 | 0xFF success |

This was a key learning point: the response to one PDU must not be interpreted as the response to every message in a frame. The initial manual review identified the write response; the subsequent cross-check recovered the setup and rejected read responses.

The capture also used 1200SYM symbolic addressing. I inspected the memory area, symbolic CRC and LID rather than assuming a direct physical bit address in the absence of the PLC tag map.

## 2. Zeek: connection-level correlation

Zeek ran in a local container with networking disabled and the evidence mounted read-only. It generated approximately 28 MB of logs, including conn.log and modbus.log.

### Repetitive TCP/102 connections

The connection log showed 30,349 records from 10.10.10.30 to 10.10.10.10:

| Connection state | Records |
|---|---:|
| RSTO (originator reset) | 28,803 |
| RSTR (responder reset) | 1,490 |
| S1 (established; no termination observed) | 45 |
| REJ (rejected) | 11 |
| Total | 30,349 |

30,347 records contained zero application bytes in both directions. Two recorded connections carried application data. The busiest ten one-minute intervals each contained 60 connections, suggesting recurring automated connection activity rather than a large short-duration burst. A connectivity check or retry loop is plausible; the capture alone does not establish its cause or a denial-of-service effect.

### Industrial discovery activity

A different source, 192.168.2.42, contacted multiple endpoints on TCP/102 and TCP/502. Most observed S7 connection attempts were rejected or unanswered; communication with 192.168.88.30 included a successful S7 Read SZL (System Status List) diagnostic response.

Zeek's modbus.log also led me to Modbus Function 43 (Encapsulated Interface Transport). Wireshark confirmed MEI type 14 (Read Device Identification). A request to 192.168.88.100 using Unit ID 0 returned a normal device-identification response, while a request using Unit ID 255 returned exception 04 (server device failure). A filter for other decoded Modbus functions from this source returned no matching frames in the capture. This supports device discovery, not a demonstrated Modbus write or process change.

## 3. Suricata: detection and verification

Suricata 8.0.8 initially generated flow and anomaly logs but loaded zero detection signatures. I diagnosed the missing rules, installed the ET Open ruleset using the official updater, and ran the analysis again in a separate output directory after resolving an offline UNIX socket permission error.

| Final run | Result |
|---|---:|
| Captured frames processed | 1,253,100 |
| Signatures processed | 53,816 |
| Alert records in fast.log | 9,255 |
| Unknown EtherType alert records | 8,630 |
| Possible Nmap User-Agent alert records | 219 |
| Possible Nmap User-Agent alerts associated with 192.168.2.42 | 36 |

These are alert records, not counts of confirmed attacks. The first five inspected Nmap-related alert records identified 192.168.2.42 as their source. The large unknown-EtherType category was kept separate from actionable discovery evidence.

### Packet-level validation of the Nmap alert

I returned to Wireshark and verified **frame 575958**:

- Source: 192.168.2.42
- Destination: 192.168.88.115, TCP/80
- HTTP method: OPTIONS
- User-Agent: explicitly identified the Nmap Scripting Engine
- Timestamp: 2015-10-21 11:04:16.491596 UTC

The header is self-reported, but together with the multi-endpoint S7 and Modbus activity and Suricata detections it provides strong evidence of network and industrial device discovery. It does not establish whether the activity was an authorized inventory, maintenance, security assessment, or unauthorized reconnaissance.

## 4. Security assessment and recommendations

| Observation | Assessment | Recommended validation |
|---|---|---|
| Multi-endpoint diagnostic and identification requests, Nmap-identifying HTTP headers | Discovery/reconnaissance-like activity; strong evidence | Verify source asset ownership and authorized assessment or maintenance records |
| Repetitive TCP/102 connections with nearly all zero-payload records | Abnormal connection pattern; cause undetermined | Compare the pattern against the expected communications baseline and PLC availability logs |
| Accepted S7 write messages | Confirmed protocol-level writes; authorization and process impact unknown | Review approved change records, engineering logs, tag map and process history |
| Rejected S7 read items and Modbus exceptions | Access or execution failures observed | Correlate each failure with the exact transaction and authorized device configuration |

For a production environment, I would verify these findings with asset inventory, approved access policies and maintenance records before recommending isolation or network changes. Any control action must be coordinated with operations and safety personnel.

## Lessons learned

- Start with evidence integrity and keep analysis offline.
- Distinguish frames, protocol messages, TCP connections and IDS alerts.
- Use Zeek to identify patterns at scale; inspect selected packets in Wireshark to validate findings.
- Verify IDS rule loading before interpreting absent alerts.
- Correlate an alert with the underlying traffic and separate observed behavior from inferred intent.

**References:** [Wireshark S7Comm dissector](https://github.com/wireshark/wireshark/blob/master/epan/dissectors/packet-s7comm.c), [Suricata 8 quickstart and rule management](https://docs.suricata.io/en/suricata-8.0.0/quickstart.html).
