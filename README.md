# Network Traffic Analysis - Plain Text Credential Sniffing Prevention

##  Project Objective
This project demonstrates how insecure, unencrypted protocols like HTTP transmit sensitive data in plain text, making it vulnerable to packet sniffing. The goal is to highlight the importance of HTTPS/TLS encryption.

## Lab Setup & Environment
* **Hypervisor:** Oracle VM VirtualBox
* **Attacker Machine:** Kali Linux (Running Wireshark)
* **Target Machine:** Metasploitable 2 (Hosting DVWA web application)
* **Network Mode:** Host-only / NAT Network

##  Step-by-Step Methodology
1. Configured a closed virtual network between Kali Linux and Metasploitable 2.
2. Identified the target IP (`192.168.56.101`) and initiated a live packet capture on the `eth0` interface in Wireshark.
3. Opened Kali's Firefox browser and accessed the login page of Damn Vulnerable Web Application (DVWA).
4. Entered dummy credentials (`admin' / `password123`) and submitted the HTTP POST request.
5. Stopped the Wireshark capture and isolated the traffic using the display filter: `http.request.method == "POST"`.
6. Reconstructed the session layer details using Wireshark's Packet Details pane to extract the raw credentials.

## Findings & Analysis
The packet inspection revealed that the login credentials were transmitted over the network in clear, human-readable plain text without any cryptographic shielding. 

### Evidence (Extracted Credentials):
![Wireshark Proof](evidence.png)

##  Mitigation Strategies
* **Enforce HTTPS:** Implement SSL/TLS certificates (HTTPS) to encrypt data in transit.
* **Disable Weak Protocols:** Decommission legacy unencrypted services like HTTP, FTP, and Telnet.
* **Use HSTS:** Implement HTTP Strict Transport Security to force secure connections.
