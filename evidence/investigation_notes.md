# Wireshark Investigation Notes

## 1. Capture Overview

- Packets analysed: 39,427
- Capture duration: Approximately 53 minutes, 22 seconds
- Primary workstation: 10.1.17.215
- Hostname: DESKTOP-L8C5GSJ
- Tool: Wireshark

## 2. Victim Identification

Identified the Windows workstation using DHCP and NBNS traffic.

Observed:
- IPv4: 10.1.17.215
- MAC: 00:d0:b7:26:4a:74
- Hostname: DESKTOP-L8C5GSJ
- Gateway: 10.1.17.1
- DNS server: 10.1.17.2

## 3. DNS Investigation

Filters used:

```text
dns
dns && ip.addr == 10.1.17.215
dns.flags.rcode == 3
dns.qry.type == 1
dns.qry.type == 28
dns.qry.type == 33
```

Observations:
- Investigated unusual domain lookups.
- Identified authenticatoor.org resolving to 82.221.136.26.
- Observed repeated ping3.dyngate.com queries.
- An observed DNS response for ping3.dyngate.com returned NXDOMAIN.

## 4. TCP and TLS Investigation

Filters used:

```text
tcp.stream eq 50
tcp.stream eq 50 && tcp.analysis.retransmission
tcp.stream eq 50 && tcp.analysis.out_of_order
```

Observations:
- Investigated the connection to 82.221.136.26.
- Identified TLS 1.3.
- Identified SNI: authenticatoor.org.
- Observed encrypted TLS application data.
- Application payload could not be inspected without appropriate TLS session secrets.

## 5. HTTP Investigation

Filters used:

```text
tcp.stream eq 162 && http.response.code == 404
tcp.stream eq 162 && http.response.code == 200
http && ip.addr == 5.252.153.241
```

Observations:
- Identified HTTP communication with 5.252.153.241.
- Observed three HTTP 200 responses.
- Inspected all three responses and reported the same suspicious code.
- The first inspected response contained PowerShell code.
- The code referenced C:/ProgramData/jsLeow/skqllz.ps1.
- The code included a function that constructed an HTTP request using a result value.

## 6. Additional Observation

An HTTP request to master16.teamviewer.com was observed with a DynGate-related User-Agent.

This was documented as additional context. The presence of TeamViewer-related traffic alone does not establish malicious activity.

## 7. Investigation Conclusion

The strongest finding was suspicious script-like content delivered through HTTP responses from 5.252.153.241.

The network capture establishes content delivery but does not confirm:
- Script execution.
- File creation.
- Persistence.
- Successful data exfiltration.

Endpoint investigation would be required to validate these possibilities.

## 8. Learning Outcomes

- Analysed DHCP and NBNS traffic to identify a Windows workstation.
- Investigated DNS queries and responses.
- Correlated DNS results with TCP/TLS connections.
- Analysed TLS metadata and SNI.
- Used Follow TCP Stream to inspect HTTP communication.
- Identified suspicious script delivery.
- Created an evidence-based incident timeline.
- Documented investigation limitations and recommended follow-up actions.
