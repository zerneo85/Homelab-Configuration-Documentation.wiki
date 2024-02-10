# OPNsense Configuration

## Network Topology

- Diagram your network topology, illustrating the connection points, devices, and their relationships.
- Include WAN, LAN, DMZ, and any other network segments.

## OPNsense Hardware/VM Details

- Document the specifications of the hardware or virtual machine where OPNsense is installed.
![Hardware Specs](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_VM_Specs.png)

## OPNsense Firmware
![Firmware](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firmware.png)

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
- WAN_Surf_NL
  - Subnet: 10.14.0.2/16
  - Gateway: 10.14.0.1

![OPN_Interfaces_WAN_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Interfaces_WAN_Surf_NL.png)


## Gateways
![OPN_Gateways_WAN_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Gateways_WAN_Surf_NL.png)


## Firewall Rules

- List the configured firewall rules for each interface.
- Specify source and destination IP addresses, ports, and protocols.
### Firewall Rule Interface VPN
![OPN_Firewall_Rule_VPN_In](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rule_VPN_In.png)
![OPN_Firewall_Rules_VPN](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main//images/OPN_Firewall_Rules_VPN.png)

### Firewall Rule Interface Floating
![OPN_Firewall_Rules_Floating](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rules_Floating.png)
![OPN_Firewall_Rules_Floating_Outbound](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rules_Floating_Outbound.png)




## NAT (Network Address Translation)

- Document any NAT configurations, including Port Forwarding or 1:1 NAT mappings.
### Nat rule for Surf_NL outgoing traffic
![OPN_Firewall_NAT_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_NAT_Surf_NL.png)


## VPN Configuration
I have setup 2 types of VPN but for both i have choosen WireGuard as underlying technology:
- Split Tunnel Site to Site with a VPN provider
 - Connected to a couple of countries like NL and Greece
- Remote access to Homelab

#### Important document for setup WireGuard selective routing to external vpn endpoint
PLEASE READ THIS DOCUMENT BECAUSE IT HAS BEEN MY MAIN GUIDE FOR SETTING UP VPN
[Wireguard selective routing](https://docs.opnsense.org/manual/how-tos/wireguard-selective-routing.html)


#### Split Tunnel Site to Site with a VPN provider
### Setup VPN Provider Menu
![Surf_VPN_Menu](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Menu.png)
![Surf_VPN_Key_Pair_Menu](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pair_Menu.png)

### Create public endpoint and generate keys for Wireguard peer
![Surf_VPN_Key_Pairs_Generate](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pairs_Generate.png)
![Surf_VPN_Key_Pair_Location](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pair_Location.png)
![Surf_VPN_Key_Pairs_Public](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pairs_Public.png)
![Surf_VPN_Key_Pairs_Generated_Download_Config](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pairs_Generated_Download_Config.png)
![Surf_VPN_Key_Pairs_Configured_Config_File](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pairs_Configured_Config_File.png)

### Upload public key from Wireguard instance to VPN provider
![Surf_VPN_Key_Pairs_Upload_Name](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/Surf_VPN_Key_Pairs_Upload_Name.png)



### Setup Wireguard Instance
![WG_Instance_Surf](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/WG_Instance_Surf.png)

### Setup Wireguard Peer
![WG_Peers_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/WG_Peers_Surf_NL.png)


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

### Troubleshooting VPN 
#### Public IP VPN
![TS_Get_public_IP](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/TS_Get_public_IP.png)

#### Ping and nslookup VPN
![TS_Get_Ping_NSlookup](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/TS_Get_Ping_NSlookup.png)

#### Traceroute VPN
![TS_Get_Traceroute](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/TS_Get_Traceroute.png)




## Security Measures

- Detail any security measures implemented, such as intrusion detection or prevention systems.

## Notes and Considerations

- Add any additional notes, special configurations, or considerations.

Ensure that your documentation is clear, up-to-date, and includes any relevant changes or updates to your OPNsense configuration. Regularly review and update the documentation as your network evolves.
