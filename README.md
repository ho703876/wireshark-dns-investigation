# wireshark-dns-investigation
practical dns traffic analysis using wireshark for soc analyst learning 

Wireshark DNS Traffic Investigation

Project Overview

This project demonstrates practical network traffic analysis using Wireshark. The objective is to investigate DNS queries and responses, understand DNS record types, and identify normal and unsuccessful DNS resolution activity.

Tools Used

- Wireshark
- Windows
- DNS protocol analysis

Project Objectives

- Analyse captured network traffic.
- Identify DNS queries and responses.
- Understand A, AAAA, and CNAME records.
- Investigate DNS resolution failures.
- Understand DNS traffic from a SOC Analyst perspective.

Investigation Activities

1. Protocol Hierarchy Analysis

Examined network protocols and their distribution in the captured traffic.

2. DNS Query Analysis

Investigated DNS queries, including:

- "wpad.lan"
- DNS query type A
- DNS query type AAAA

3. DNS Response Analysis

- Matched DNS queries with their corresponding responses.
- Identified unsuccessful DNS resolution responses (No such name).
- Examined DNS response records.

4. Security Observations

Repeated WPAD DNS queries were observed. These may be associated with automatic proxy discovery.

Repeated queries alone do not establish malicious activity.

Key Concepts Learned

- DNS resolution
- IPv4 and IPv6
- A and AAAA records
- CNAME records
- DNS response codes
- UDP port 53
- Basic network traffic investigation

Project Files

- "captures/" – Original Wireshark packet capture.
- "reports/" – DNS investigation report.

Conclusion

This project provided hands-on experience in DNS traffic analysis using Wireshark and helped develop foundational network investigation skills relevant to entry-level SOC Analyst roles.

Note: This is a learning project based on captured network traffic, not a confirmed security incident.
