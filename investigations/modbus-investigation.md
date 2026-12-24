# Case 02: Modbus/TCP Security Investigation

## Objective
Investigate a simulated production-line interruption and correlate industrial network activity with observable process behavior.

## Lab Environment
Factory I/O and OpenPLC connected within an isolated, authorized training network.

## Methodology
1. Established a normal production baseline.
2. Monitored Modbus/TCP coil read and write operations using Wireshark.
3. Compared network traffic before and during the simulated interruption.
4. Correlated write requests with PLC responses and process behavior.
5. Recorded the source, timeline, and observed operational impact.

## Findings
- Normal production baseline: 40 products per minute.
- Four write requests were observed with corresponding successful responses.
- A change in the simulated control signal coincided with a temporary line interruption of approximately 10 seconds.
- No quantified production loss was established.

## Recommendations
- Review firewall rules and restrict PLC access to authorized industrial clients.
- Monitor unexpected industrial write operations.
- Preserve packet captures and correlate network evidence with operational logs.

## Conclusion
This controlled exercise demonstrated the importance of connecting network-level evidence to physical process behavior. It was an authorized laboratory simulation, not a real-world security incident.
