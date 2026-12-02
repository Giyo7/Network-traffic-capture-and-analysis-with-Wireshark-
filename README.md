# Network-traffic-capture-and-analysis-with-Wireshark
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
Wireshark Packet Capture and Filter Usage

## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info
Selecting Port 443 for HTTPS Traffic

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/34ab9eb8-2bf0-49c3-bd90-19c063682859" />

- TCP SYN Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0e848cad-74af-402b-bb2f-dda95f9063cc" />

- UDP Filtering
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/50c0883f-07f1-435b-a4ad-770d315a9938" />

- Name resolution for Ease
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6e78f362-bd93-405e-9c6e-7a5c52e4e2e2" />

 - Select a Conversation
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1248dcca-2681-4ec8-9ad4-c3bd1f492e2a" />

Selected Conversation for further analysis
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bfb3fb2d-37cd-46ef-9610-d69edcddbe93" />

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
