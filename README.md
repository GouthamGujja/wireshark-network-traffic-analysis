# wireshark-network-traffic-analysis
SOC-style network traffic investigation using Wireshark and a training PCAP.
# Network Traffic Analysis & Threat Hunting Using Wireshark

## Project Overview
This project documents a network traffic investigation performed using Wireshark on a training PCAP from Malware-Traffic-Analysis.net.

The objective was to identify a potentially affected Windows workstation, investigate suspicious DNS and network communications, analyse HTTP/TLS traffic, and document findings in a SOC-style incident report.

## Tools Used
- Wireshark
- Windows network protocol analysis
- DNS, TCP, HTTP and TLS investigation

## Investigation Highlights
- Analysed a 39,427-packet network capture.
- Identified the Windows workstation `10.1.17.215` (`DESKTOP-L8C5GSJ`).
- Investigated suspicious DNS queries and correlated resolved domains with network connections.
- Analysed TLS communication and identified SNI information.
- Identified three HTTP 200 responses containing the same reported suspicious script-like content from `5.252.153.241`.
- Documented indicators, an event timeline, investigation limitations and recommended SOC follow-up actions.

## Key Finding
Repeated HTTP communication with `5.252.153.241` returned suspicious script-like content. The first inspected response contained PowerShell code referencing:

`C:\ProgramData\jsLeow\skqllz.ps1`

The PCAP confirms content delivery, but does not independently prove script execution, persistence or successful data exfiltration.

## Repository Contents
- `report/` — Investigation report
- `screenshots/` — Wireshark evidence screenshots
- `evidence/` — IOC list and investigation notes

## Investigation Report
See [`report/Final_Investigation_Report.pdf`](report/Final_Investigation_Report.pdf) for the full investigation.

## Skills Demonstrated
- Packet capture analysis
- DNS investigation
- TCP stream analysis
- HTTP and TLS inspection
- Network traffic correlation
- IOC documentation
- Incident timeline creation
- Evidence-based security reporting

## Evidence Source
Training PCAP provided by [Malware-Traffic-Analysis.net](https://www.malware-traffic-analysis.net/).

This repository contains analysis notes and selected screenshots. The original training PCAP and potentially malicious content are not redistributed.

## Disclaimer
This is an educational lab investigation using a training PCAP. Findings are based on network evidence and should not be interpreted as confirmation of endpoint compromise.
