# OPNsense Web Traffic Filtering and Inspection Lab

## Project Overview

This project focuses on implementing and evaluating a web traffic filtering and inspection system using OPNsense.

The lab demonstrates how network security components can work together to control web access, inspect HTTP traffic, and detect malicious files in a controlled virtual environment.

The project is developed as part of a final-year technical training project in Computer Networks and Information Systems.

## Objectives

- Implement web traffic filtering using OPNsense and Squid.
- Integrate ICAP-based content inspection using C-ICAP.
- Integrate ClamAV for malware detection.
- Test the inspection workflow using the harmless EICAR antivirus test file.
- Evaluate filtering and malware detection results.

## Lab Environment

The environment is built using Oracle VirtualBox and consists of:

- OPNsense firewall.
- Windows 11 client.
- Debian server.
- Separate network segments for users, servers, and remote clients.

## Network Architecture

| Network | Subnet | Gateway |
|---|---|---|
| Users LAN | 192.168.10.0/24 | 192.168.10.1 |
| Server LAN | 192.168.20.0/24 | 192.168.20.1 |
| Remote LAN | 192.168.30.0/24 | 192.168.30.1 |

## Technologies Used

| Technology | Purpose |
|---|---|
| OPNsense | Firewall and network security |
| Squid | Web proxy and traffic filtering |
| C-ICAP | ICAP content inspection |
| ClamAV | Antivirus scanning |
| Debian | Server environment |
| Windows 11 | Client environment |
| VirtualBox | Virtualization platform |

## Malware Detection Testing

The lab uses the EICAR Standard Anti-Virus Test File to validate the antivirus inspection workflow.

EICAR is a harmless industry-standard test pattern designed to test antivirus detection mechanisms. It is not a real virus.

The inspection workflow integrates:

1. Squid web proxy.
2. C-ICAP content adaptation.
3. ClamAV antivirus scanning.

The observed test result includes the detection signature `Eicar-Test-Signature`.

## Project Status

The core lab environment and EICAR detection workflow have been implemented and tested.

The network topology documentation and laboratory screenshots are now available in this repository.

Further configuration details and evaluation results may be added as the project documentation develops.
## Disclaimer

This repository documents an educational laboratory environment. Testing is performed in a controlled virtualized setup using harmless test files.

No production network or third-party system is targeted.

---

**Author:** Mamine Mohammed Zakaria  
**Field:** Computer Networks and Information Systems  
**Project:** Final-Year Technical Training Project
---

## Project Documentation

- [Network Topology](docs/network-topology.md)
- [Screenshots and Lab Evidence](https://github.com/maminemohammedzakaria71/opnsense-web-traffic-inspection/tree/main/docs/images)
