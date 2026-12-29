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
- Evaluate HTTPS traffic inspection and content blocking.

## Lab Environment

The environment is built using Oracle VirtualBox and consists of:

- OPNsense firewall.
- Windows 11 client.
- Debian 13 server.
- Nginx web server.
- Separate network segments for users, servers, and remote clients.

## Network Architecture

| Network | Subnet | OPNsense Gateway |
|---|---|---|
| USERS-LAN | `192.168.10.0/24` | `192.168.10.1` |
| SERVER-LAN | `192.168.20.0/24` | `192.168.20.1` |
| REMOTE-LAN | `192.168.30.0/24` | `192.168.30.1` |
| Management LAN | `192.168.215.0/24` | `192.168.215.2` |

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

The test file is hosted on the Debian server at:

`/var/www/html/eicar.com.txt`

The inspection workflow includes:

1. HTTPS traffic handling through the Squid proxy.
2. Content inspection using C-ICAP.
3. Antivirus scanning using ClamAV.
4. Malware detection and reporting.
5. Blocking of detected content by Squid.

### Observed Test Results

- ClamAV detected `Eicar-Test-Signature` with the status `FOUND`.
- C-ICAP reported `VIRUS DETECTED` and `MALWARE FOUND`.
- Squid blocked access and returned an `HTTP 403 Forbidden` response to the client over the HTTPS connection.

EICAR is a harmless, standardized antivirus test file. It is not a real virus.

## Laboratory Screenshots

The following screenshots document the main configuration and testing stages.

| Screenshot | Description |
|---|---|
| [02 – OPNsense Interfaces](docs/images/02-opnsense-interfaces.png) | OPNsense network interface configuration |
| [03 – Squid General Settings](docs/images/03-squid-general-settings.png) | General Squid proxy settings |
| [04 – Squid Forward Proxy](docs/images/04-squid-forward-proxy.png) | Forward proxy configuration |
| [05 – C-ICAP](docs/images/05-c-icap.png) | C-ICAP content inspection configuration |
| [06 – ClamAV](docs/images/06-clamav.png) | ClamAV antivirus configuration |
| [07 – Successful Web Access](docs/images/07-successful-web-access.png) | Successful web access test |
| [08 – EICAR Detection and Blocking](docs/images/08-eicar-detection-and-blocking.png) | EICAR detection and blocking evidence |
| [09 – Malware Detection](docs/images/09-malware.png) | Malware detection evidence |

[Browse all laboratory screenshots](docs/images/)

## Project Status

The core laboratory environment and EICAR detection and blocking workflow have been implemented and tested.

Network topology documentation and laboratory screenshots are included in this repository.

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
- [Screenshots and Lab Evidence](docs/images/)
