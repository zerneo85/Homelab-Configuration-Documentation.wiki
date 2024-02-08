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
           [WAN]
       ---------
      |         |
      | Subnet: |
      |  Public |
      |         |
      ---------
        |
        |
[WAN_VLAN_300]
      | Subnet: VLAN 300
      |
 [LAN] ---------------
      | Subnet: Internal
      |
[Home_VLAN_10]
      | Subnet: 192.168.10.0/24
      |
[IoT_VLAN_20]
      | Subnet: 192.168.20.0/24
      |
[MGT_VLAN_30]
      | Subnet: 192.168.30.0/24
      |
[Guest_VLAN_40]
      | Subnet: 192.168.40.0/24
      |
[VPN_VLAN_50]
      | Subnet: 192.168.50.0/24
      |
[WAN_VPN]


In this updated representation:
- Subnet information is added below each interface.
- The WAN subnet is labeled as "Public" to indicate it's a public IP space.
- Subnet masks are assumed to be /24 for simplicity, but you can adjust them based on your actual network requirements.
- Lines still represent the connections between the interfaces.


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
