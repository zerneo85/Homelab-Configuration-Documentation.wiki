# OPNsense Configuration Documentation

## Network Topology

- Diagram your network topology, illustrating the connection points, devices, and their relationships.
- Include WAN, LAN, DMZ, and any other network segments.

## OPNsense Hardware/VM Details

- Document the specifications of the hardware or virtual machine where OPNsense is installed.

## Access Information

- Document the login credentials for accessing the OPNsense web interface.
- Specify whether you're using the default ports or if any custom ports are configured.

## Basic Configuration

- Record the basic settings, such as hostname, domain, and timezone.
- Note the WAN and LAN IP addresses and subnet masks.

## Interfaces Configuration

'''mermaid
graph TD;

subgraph WAN_VLAN_300
  A[WAN]
  style A fill:#79b8ff,stroke:#005dad,stroke-width:2px;
end

subgraph LAN
  B[LAN]
  style B fill:#c2e0c6,stroke:#4d8c4a,stroke-width:2px;
end

subgraph Home_VLAN_10
  C[Home]
  style C fill:#ffd699,stroke:#e88e00,stroke-width:2px;
end

subgraph IoT_VLAN_20
  D[IoT]
  style D fill:#ffcc66,stroke:#e07e00,stroke-width:2px;
end

subgraph MGT_VLAN_30
  E[MGT]
  style E fill:#ff9999,stroke:#e74c3c,stroke-width:2px;
end

subgraph Guest_VLAN_40
  F[Guest]
  style F fill:#ffb366,stroke:#e07e00,stroke-width:2px;
end

subgraph VPN_VLAN_50
  G[VPN]
  style G fill:#ff6666,stroke:#e74c3c,stroke-width:2px;
end

subgraph WAN_VPN
  H[WAN_VPN]
  style H fill:#b3b3b3,stroke:#666666,stroke-width:2px;
end

A -->|VLAN 300| B;
B -->|Untagged| C;
B -->|VLAN 10| D;
B -->|VLAN 20| E;
B -->|VLAN 30| F;
B -->|VLAN 40| G;
G -->|VLAN 50| H;
'''


## Firewall Rules

- List the configured firewall rules for each interface.
- Specify source and destination IP addresses, ports, and protocols.

## NAT (Network Address Translation)

- Document any NAT configurations, including Port Forwarding or 1:1 NAT mappings.

## VPN Configuration

- If VPNs are configured, document the type (OpenVPN, IPSec, etc.).
- Include settings such as authentication methods, encryption algorithms, and tunnel endpoints.

## DNS and DHCP

- Document the DNS server settings.
- Include DHCP configurations for LAN or other interfaces.

## Services

- List and document enabled services like DHCP, DNS, NTP, etc.

## Captive Portal

- If you're using Captive Portal for guest network access, document its configuration.

## Logging and Monitoring

- Specify the log settings and where logs are stored.
- Document any monitoring tools or settings in use.

## Packages/Plugins

- If you have installed any additional packages or plugins, document them and their configurations.

## High Availability

- Document any configurations related to high availability if you have a redundant setup.

## Backups

- Describe the backup strategy in place for OPNsense configurations.

## Troubleshooting Information

- Include information about where to find logs or other diagnostic tools.

## Security Measures

- Detail any security measures implemented, such as intrusion detection or prevention systems.

## Notes and Considerations

- Add any additional notes, special configurations, or considerations.

Ensure that your documentation is clear, up-to-date, and includes any relevant changes or updates to your OPNsense configuration. Regularly review and update the documentation as your network evolves.
