# Network Scanning Project

## Objective
Learn to discover open ports on devices in a local network to understand network exposure and potential security risks.

## Tools Used
- **Nmap** – for port scanning and service detection  
- **Wireshark** – for packet capture and analysis  

## Procedure
1. Installed Nmap and Wireshark.  
2. Identified the local IP range  
3. Performed TCP SYN scans using Nmap to find open ports:
   ```bash
   nmap -sS -p- 192.168.1.0/24
