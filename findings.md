# Wireshark Network Traffic Analysis Findings

## Objective
Capture and analyze network traffic to identify DNS requests, encrypted communications, and TCP behavior using Wireshark.

## Environment
- Windows 11
- Wireshark
- Home Network

## DNS Analysis

Observed successful DNS queries and responses for:

- chatgpt.com
- alive.github.com
- ssl.gstatic.com
- services.adremover.org

DNS responses successfully resolved domain names to public IP addresses.

## TLS Analysis

Observed encrypted HTTPS communications using:

- TLSv1.2
- TLSv1.3

Identified TLS Client Hello packets containing:

- alive.github.com

This demonstrated encrypted web communications between the workstation and external services.

## TCP Analysis

Observed:

- TCP handshakes
- ACK packets
- FIN/ACK session termination
- TCP retransmissions
- Duplicate acknowledgements

These indicators can be used to investigate packet loss, latency issues, or communication problems.

## Key Findings

- Successfully captured and analyzed DNS traffic.
- Identified encrypted TLS communications.
- Investigated TCP session establishment and termination.
- Observed network anomalies including retransmissions and duplicate ACKs.
- Documented traffic generated from normal web browsing activity.

## Skills Demonstrated

- Packet Capture
- Network Traffic Analysis
- DNS Investigation
- TCP Analysis
- TLS Inspection
- Wireshark
- Cybersecurity Documentation
