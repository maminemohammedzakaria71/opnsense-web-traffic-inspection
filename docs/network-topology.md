# Network Topology

## OPNsense HTTPS Traffic Filtering and Inspection Lab

This diagram illustrates the logical architecture of the virtualized network security lab. The environment uses OPNsense, Squid, C-ICAP, and ClamAV to inspect web traffic and detect malicious content transmitted through HTTPS.

The interface addresses shown below are based on the recorded laboratory configuration. Their current operational status has not been independently verified.

## Network Architecture

```mermaid
flowchart TB
    Internet((Internet))

    subgraph Firewall["OPNsense Firewall"]
        direction TB

        WAN["WAN - em1<br/>10.0.4.3/24<br/>Gateway: 10.0.4.1"]
        LAN["LAN - em0<br/>192.168.215.2/24<br/>Management"]
        OPT1["OPT1 - em2<br/>192.168.10.1/24"]
        OPT2["OPT2 - em3<br/>192.168.20.1/24"]
        OPT3["OPT3 - em4<br/>192.168.30.1/24"]

        subgraph Inspection["Web Traffic Inspection Services"]
            Squid["Squid Proxy<br/>192.168.10.1:3130"]
            ICAP["C-ICAP<br/>127.0.0.1:1344"]
            ClamAV["ClamAV<br/>127.0.0.1:3310"]

            Squid -->|"Content inspection"| ICAP
            ICAP -->|"Antivirus scanning"| ClamAV
            ClamAV -->|"EICAR detection result"| ICAP
            ICAP -->|"Inspection result"| Squid
        end
    end

    subgraph Users["USERS-LAN - 192.168.10.0/24"]
        Windows["Windows 11 Client<br/>192.168.10.153"]
    end

    subgraph Servers["SERVER-LAN - 192.168.20.0/24"]
        Debian["Debian 13 Server<br/>192.168.20.10"]
        Nginx["Nginx Web Server"]
        EICAR["EICAR Test File<br/>/var/www/html/eicar.com.txt<br/>68 bytes"]

        Debian --> Nginx
        Nginx --> EICAR
    end

    subgraph Remote["REMOTE-LAN - 192.168.30.0/24"]
        RemoteClient["Remote Client<br/>Endpoint connectivity not verified"]
    end

    Internet --> WAN

    OPT1 --- Windows
    OPT2 --- Debian
    OPT3 --- RemoteClient

    Windows -->|"HTTPS request via proxy"| Squid
    Squid -->|"HTTPS web request"| Nginx
    Nginx -->|"HTTPS response containing test content"| Squid

    Squid -->|"HTTP 403 Forbidden over HTTPS"| Windows
```

## OPNsense Network Interfaces

| Interface | Function | IP Address |
|---|---|---|
| em0 - LAN | Management network | `192.168.215.2/24` |
| em1 - WAN | External network connection | `10.0.4.3/24` |
| em2 - OPT1 | USERS-LAN | `192.168.10.1/24` |
| em3 - OPT2 | SERVER-LAN | `192.168.20.1/24` |
| em4 - OPT3 | REMOTE-LAN | `192.168.30.1/24` |

**WAN default gateway:** `10.0.4.1`

## Network Devices

### USERS-LAN
- Network: `192.168.10.0/24`
- Gateway: `192.168.10.1`
- Windows 11 client: `192.168.10.153`

### SERVER-LAN
- Network: `192.168.20.0/24`
- Gateway: `192.168.20.1`
- Debian 13 server: `192.168.20.10`
- Nginx web server.
- EICAR test file hosted at `/var/www/html/eicar.com.txt`.

### REMOTE-LAN
- Network: `192.168.30.0/24`
- Gateway: `192.168.30.1`
- OPNsense interface: `em4 - OPT3`
- Remote client endpoint connectivity has not been confirmed.

## HTTPS Traffic Inspection Workflow

The laboratory uses HTTPS traffic inspection to evaluate the detection and blocking of malicious test content.

The documented inspection workflow is:

1. The Windows 11 client initiates an HTTPS request through the Squid proxy.
2. Squid handles the web request and applies the configured inspection policy.
3. The requested content is submitted to C-ICAP for inspection.
4. C-ICAP uses ClamAV to scan the content.
5. ClamAV detects the EICAR test signature.
6. C-ICAP reports the malware detection result to Squid.
7. Squid blocks access to the detected content and returns an HTTP `403 Forbidden` response to the client over the HTTPS connection.

## Web Inspection Services

| Service | Address | Function |
|---|---|---|
| Squid Proxy | `192.168.10.1:3130` | Web proxy and traffic filtering |
| C-ICAP | `127.0.0.1:1344` | ICAP content inspection |
| ClamAV | `127.0.0.1:3310` | Antivirus scanning |

## EICAR Malware Detection Test

The laboratory uses the EICAR Standard Anti-Virus Test File to validate the HTTPS content inspection and malware detection workflow.

**Test file location:**

`/var/www/html/eicar.com.txt`

**File size:** 68 bytes.

EICAR is a harmless, standardized antivirus test pattern. It is not a real virus and is designed to validate antivirus detection mechanisms.

### Observed Test Results

The recorded test results were:

- **ClamAV:** Detected `Eicar-Test-Signature` with the status `FOUND`.
- **C-ICAP:** Reported `VIRUS DETECTED` and `MALWARE FOUND`.
- **Squid:** Blocked access to the detected test content and returned `HTTP 403 Forbidden` to the Windows 11 client over the HTTPS connection.

The HTTP `403 Forbidden` status indicates that access to the requested content was denied following malware detection. HTTPS describes the protected transport connection, while HTTP `403` is the response status code.

## Verification Notes

The interface addresses and network assignments reflect the recorded laboratory configuration. Successful connectivity between OPNsense and the Debian server was previously verified using Ping and SSH.

The EICAR detection workflow was tested, with the detection results recorded by ClamAV, C-ICAP, and Squid.

The current operational status of all network interfaces and the connectivity of the Remote-LAN endpoint have not been independently verified.
