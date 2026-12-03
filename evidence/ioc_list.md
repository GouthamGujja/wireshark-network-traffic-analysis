# Indicators of Compromise (IOC) List

## Project
Network Traffic Analysis & Threat Hunting Using Wireshark

## 1. Internal Host

| Indicator | Type | Description |
|---|---|---|
| 10.1.17.215 | Internal IP | Suspected affected Windows workstation |
| DESKTOP-L8C5GSJ | Hostname | Identified workstation |
| 00:d0:b7:26:4a:74 | MAC address | Workstation MAC address |

## 2. External IP Addresses

| IP Address | Type | Observation |
|---|---|---|
| 5.252.153.241 | External IP | HTTP server returning suspicious script-like content |
| 82.221.136.26 | External IP | Destination associated with authenticatoor.org |
| 217.70.186.109 | External IP | Destination associated with appointedtimeagriculture.com |
| 185.188.32.26 | External IP | Destination of DynGate/TeamViewer-host HTTP request |

## 3. Suspicious Domains

| Domain | Observation |
|---|---|
| authenticatoor.org | DNS resolution followed by TLS communication |
| google-authenticator.burleson-appliance.net | Suspicious domain in the training exercise context |
| appointedtimeagriculture.com | DNS resolution followed by TLS communication |
| ping3.dyngate.com | Repeated DNS queries; NXDOMAIN response observed |

## 4. File Path Referenced in Delivered Content

`C:\ProgramData\jsLeow\skqllz.ps1`

This path was referenced in the PowerShell code observed in the HTTP response. File creation or execution was not confirmed.

## 5. Important Notes

- These indicators were observed during analysis of a training PCAP.
- Their presence does not independently prove that every listed IP or domain is malicious.
- The original PCAP did not establish successful script execution or data exfiltration.
- Validate indicators using additional endpoint and threat-intelligence evidence before treating them as confirmed malicious infrastructure.

**Source:** Malware-Traffic-Analysis.net training PCAP.
