# OPNsense HTTPS Traffic Filtering and Inspection Lab

## Project Overview

This project focuses on implementing and evaluating a web traffic filtering and inspection system using OPNsense.

The laboratory demonstrates how network security components work together to manage web traffic, inspect HTTPS content, and detect malicious files in a controlled virtual environment.

The project is developed as part of a final-year technical training project in Computer Networks and Information Systems.

## Objectives

- Implement web traffic filtering using OPNsense and Squid.
- Integrate ICAP-based content inspection using C-ICAP.
- Integrate ClamAV for malware detection.
- Test malware detection using the harmless EICAR antivirus test file.
- Evaluate the effectiveness of HTTPS traffic inspection and content blocking.

## Lab Environment

The environment is built using Oracle VirtualBox and consists of:

- OPNsense firewall.
- Windows 11 client.
- Debian 13 server.
- Nginx web server.
- Separate network segments for users, servers, and remote clients.

## Network Architecture

The laboratory uses the following network segments:

| Network | Subnet | OPNsense Gateway |
|---|---|---|
| USERS-LAN | `192.168.10.0/24` | `192.168.10.1` |
| SERVER-LAN | `192.168.20.0/24` | `192.168.20.1` |
| REMOTE-LAN | `192.168.30.0/24` | `192.168.30.1` |

### Main Devices

- Windows 11 client: `192.168.10.153`
- Debian 13 server: `192.168.20.10`
- OPNsense WAN: `10.0.4.3/24`
- WAN gateway: `10.0.4.1`

## Technologies Used

| Technology | Purpose |
|---|---|
| OPNsense | Firewall and network security |
| Squid | Web proxy and traffic filtering |
| C-ICAP | ICAP-based content inspection |
| ClamAV | Antivirus scanning and malware detection |
| Debian 13 | Server environment |
| Nginx | Web server |
| Windows 11 | Client environment |
| VirtualBox | Virtualization platform |

## HTTPS Traffic Inspection and Malware Detection

The laboratory integrates Squid, C-ICAP, and ClamAV to inspect web content and detect malicious test files.

The EICAR Standard Anti-Virus Test File is used to validate the malware detection workflow.

The documented test file is hosted on the Debian server at:

`/var/www/html/eicar.com.txt`

The inspection workflow includes:

1. HTTPS traffic handling through the Squid proxy.
2. Content inspection using C-ICAP.
3. Antivirus scanning using ClamAV.
4. Malware detection and reporting.
5. Blocking of the detected content by Squid.

### Observed Test Results

- ClamAV detected `Eicar-Test-Signature` with the status `FOUND`.
- C-ICAP reported `VIRUS DETECTED` and `MALWARE FOUND`.
- Squid blocked access and returned `HTTP 403 Forbidden` to the client over the HTTPS connection.

EICAR is a harmless industry-standard antivirus test pattern. It is not a real virus.

## Project Status

The core laboratory environment and EICAR malware detection workflow have been implemented and tested.

The network topology documentation and laboratory screenshots are available in this repository.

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

- [Network Topology](https://github.com/maminemohammedzakaria71/opnsense-web-traffic-inspection/blob/main/docs/network-topology.md)
- [Screenshots and Lab Evidence](https://github.com/maminemohammedzakaria71/opnsense-web-traffic-inspection/tree/main/docs/images)
