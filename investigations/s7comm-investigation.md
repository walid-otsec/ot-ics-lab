# Case 01: S7Comm Traffic Investigation

## Objective
Analyze an industrial network capture without prior knowledge of its contents, identify communication patterns, and assess potential security anomalies.

## Evidence
- Publicly released industrial training capture: 246,137 packets.
- Analysis performed with Wireshark.
- Primary industrial protocol: Siemens S7Comm.

## Methodology
1. Identified industrial protocol traffic and communicating endpoints.
2. Distinguished Read Var and Write Var operations.
3. Correlated S7Comm Job requests with Ack Data responses.
4. Excluded duplicate observations when counting unique operations.
5. Examined TCP connection behavior and return codes.

## Findings

| Endpoint | Unique read requests | Unique write requests |
|---|---:|---:|
| Client A | 23,709 | 5 |
| Client B | 0 | 18 |
| Total | 23,709 | 23 |

All 23 unique write responses returned a success code.

## Conclusion
The capture contains successful industrial write operations. However, without authorization records, device configuration, and process data, the available evidence is insufficient to confirm a cyberattack or physical impact.

## Lessons Learned
- A successful protocol response does not establish authorization.
- Distinguish individual packets from unique transactions.
- Correlate network evidence with operational context before drawing conclusions.

## Dataset Attribution
[4SICS Geek Lounge PCAP collection — Netresec](https://www.netresec.com/?page=PCAP4SICS). Captured and shared with permission from CS3Sthlm.

This investigation was conducted for educational purposes using passive analysis of a publicly released training dataset.
