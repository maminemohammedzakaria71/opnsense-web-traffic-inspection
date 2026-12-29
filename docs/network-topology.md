
# Network Topology

## OPNsense Web Traffic Filtering and Inspection

This diagram illustrates the logical architecture of the virtualized security lab.

```mermaid
flowchart TB
    Internet((Internet))

    subgraph Firewall["OPNsense Firewall"]
        WAN["WAN - em1<br/>10.0.4.3/24"]
        LAN["LAN - em0<br/>192.168.215.2/24"]
        OPT1["OPT1 - em2<br/>192.168.10.1/24"]
        OPT2["OPT2 - em3<br/>192.168.20.1/24"]

        subgraph Inspection["Web Inspection Services"]
            Squid["Squid Proxy<br/>Port 3130"]
            ICAP["C-ICAP<br/>127.0.0.1:1344"]
            ClamAV["ClamAV<br/>127.0.0.1:3310"]
            Squid --> ICAP
            ICAP --> ClamAV
        end
    end

    subgraph Users["USERS-LAN - 192.168.10.0/24"]
        Windows["Windows 11<br/>192.168.10.153"]
    end

    subgraph Servers["SERVER-LAN - 192.168.20.0/24"]
        Debian["Debian 13<br/>192.168.20.10"]
        Nginx["Nginx Web Server"]
        Debian --> Nginx
    end

    subgraph Remote["REMOTE-LAN - 192.168.30.0/24"]
        RemoteClient["Remote Client"]
    end

    Internet --> WAN
    OPT1 --- Windows
    OPT2 --- Debian
    Windows --> Squid
    Squid --> Nginx

    EICAR["EICAR Test File"]
    Block["Malware Detection - HTTP 403"]
    EICAR -.-> Squid
    ClamAV -.-> Block
</mermaid>
```

