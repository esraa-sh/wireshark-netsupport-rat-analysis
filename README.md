# Malware Traffic Analysis: NetSupport RAT Incident Report

A SOC-style packet analysis and incident report based on a training exercise from [malware-traffic-analysis.net](https://malware-traffic-analysis.net/2026/02/28/index.html) (2026-02-28, "Easy As 123"). The pcap and scenario are provided by the site. The analysis and write-up are my own.

## Scenario
A SIEM raised alerts for NetSupport Manager RAT traffic from 45.131.214.85 over TCP port 443. Using the packet capture, I identified the affected host and the user behind it, then wrote an incident report.

## Findings
| Item | Result |
|---|---|
| Infected IP | 10.2.28.88 |
| MAC address | 00:19:d1:b2:4d:ad |
| Host name | DESKTOP-TEYQ2NR |
| User account | brolf |
| Full name | Becka Rolf |

## Method
- Filtered on the alerted attacker IP (`ip.addr == 45.131.214.85`) to find the internal host
- Read the MAC address from the Ethernet II layer
- Read the host name from the NetBIOS field in Kerberos requests, and the account name from the Kerberos `CNameString`
- Read the full name from the SAMR response (`samr.samr_UserInfo21.full_name`)

## Tools
Wireshark

## Files
- `Incident_Report.pdf`: the full incident report with evidence screenshots

## What I learned
- Starting from the alert and following the evidence is more reliable than guessing by packet count
- Kerberos gives account and computer names, while SAMR gives account details such as the full name
- How to document findings so a SOC team can locate and contain a host
