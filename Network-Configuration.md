# OPNsense Configuration Documentation

## Network Topology

- Diagram your network topology, illustrating the connection points, devices, and their relationships.
- Include WAN, LAN, DMZ, and any other network segments.

## OPNsense Hardware/VM Details

- Document the specifications of the hardware or virtual machine where OPNsense is installed.
![Hardware Specs](https://github.com/zerneo85/Homelab-Configuration-Documentation/raw/branch/images/OPN_VM_Specs.png)

![Hardware Specs](https://github.com/zerneo85/Homelab-Configuration-Documentation/raw/branch/images/OPN_VM_Specs.png)


## Access Information

- Document the login credentials for accessing the OPNsense web interface.
- Specify whether you're using the default ports or if any custom ports are configured.

## Basic Configuration

- Record the basic settings, such as hostname, domain, and timezone.
- Note the WAN and LAN IP addresses and subnet masks.

## Interfaces Configuration
- WAN
  - VLAN 300
  - Subnet:
- LAN
  - Untagged
  - Subnet: 10.100.1.0/24
  - Gateway: 10.100.1.1
  - DNS: 10.100.1.3
- Home
  - VLAN 10 
  - Subnet: 10.10.1.0/24
  - Gateway: 10.10.1.1
  - DNS: 10.10.1.3
- IoT
  - VLAN 20
  - Subnet: 10.20.1.0/24
  - Gateway: 10.20.1.1
  - DNS: 10.20.1.3
- MGT
  - VLAN 30
  - Subnet: 10.30.1.0/24
  - Gateway: 10.30.1.1
  - DNS: 10.30.1.3
- Guest
  - VLAN 40
  - Subnet: 10.40.1.0/24
  - Gateway: 10.40.1.1
  - DNS: 10.40.1.3
- VPN
  - VLAN 50
  - Subnet: 10.50.1.0/24
  - Gateway: 10.50.1.1
  - DNS: 10.50.1.3
- WAN_VPN
  - Subnet: 10.100.1.0/24
  - Gateway: 10.100.1.1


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
