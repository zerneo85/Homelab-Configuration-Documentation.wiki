**OPNsense Configuration**

# Network Topology
![NTW-Servers-Network.png](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/NTW-Servers-Network.png)

# OPNsense Hardware/VM Details

- Document the specifications of the hardware or virtual machine where OPNsense is installed.
![Hardware Specs](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_VM_Specs.png)

# OPNsense Firmware
![Firmware](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firmware.png)

# Access Information

- Document the login credentials for accessing the OPNsense web interface.
- Specify whether you're using the default ports or if any custom ports are configured.


# Domain Configuration
- ClouDNS is used as external Domain Registar and for hosting of the public DNS records
- ClouDNS offers a amazing API that can be used to configure DNS challange certificate requests from let's encrypt
- Below you can find the documentation how to integrate ClouDNS in several services
[ClouDNS-Setup](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/documents/Setup-ClouDNS-Provider.pdf)

# Interfaces Configuration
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
- SEC
  - VLAN 60
  - Subnet: 10.60.1.0/24
  - Gateway: 10.60.1.1
  - DNS: 8.8.8.8
- WAN_Surf_NL
  - Subnet: 10.14.0.2/16
  - Gateway: 10.14.0.1

![OPN_Interfaces_WAN_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Interfaces_WAN_Surf_NL.png)


# Gateways
![OPN_Gateways_WAN_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Gateways_WAN_Surf_NL.png)

# Aliases
- All firewall rules and other configurations are based on Aliases.
![OPN_Firewall_Rules_Floating](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Aliases.png)


# Firewall Rules
![OPN_Firewall_Rules](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rules_Floating.png)

## Firewall Rule Interface VPN
![OPN_Firewall_Rule_VPN_In](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rule_VPN_In.png)
![OPN_Firewall_Rules_VPN](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main//images/OPN_Firewall_Rules_VPN.png)

## Firewall Rule Interface VPN Floating
![OPN_Firewall_Rules_Floating_VPN](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rules_Floating_VPN.png)
![OPN_Firewall_Rules_Floating_Outbound](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_Rules_Floating_Outbound.png)


# NAT (Network Address Translation)
- Document any NAT configurations, including Port Forwarding or 1:1 NAT mappings.
## Nat rule for Surf_NL outgoing traffic
![OPN_Firewall_NAT_Surf_NL](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/images/OPN_Firewall_NAT_Surf_NL.png)


# VPN Configuration
I have setup 2 types of VPN but for both i have choosen WireGuard as underlying technology:
- A. Split Tunnel / Selective Routing Site to Site with a VPN provider
 - Connected to a couple of countries like NL and Greece
- B. Remote access to Homelab


## A. Split Tunnel / Selective Routing Site to Site with a VPN provider
PLEASE READ THIS DOCUMENT BECAUSE IT HAS BEEN MY MAIN GUIDE FOR SETTING UP VPN
[Wireguard selective routing](https://docs.opnsense.org/manual/how-tos/wireguard-selective-routing.html)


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

# Services

- Enabled services DHCP, DNS, NTP, NGinx, Universal Plug and Play

# Captive Portal

- As captive portal the UniFi Controller is used

# Logging and Monitoring

- Specify the log settings and where logs are stored.
- Document any monitoring tools or settings in use.

# Packages/Plugins

- ACME
- Chrony
- CrowdSec
- Intrusion Detection
- Nginx
- Universal Plug and Play

# High Availability

- Not setup

# Backups

- Before every upgrade a snapshot is created in Proxmox
- Every change in configuration is saved to Google Drive

# Troubleshooting Information

- Include information about where to find logs or other diagnostic tools.


# Security Measures
- Implementation of GeopIP Block
- Implementation of CrowdSec
- Implementation of Intrusion Detection
- Implementation of Firewall rules that are loaded with IP adresses from Spamhouse, CrowdSec, and my own collection of IP to block

# Notes and Considerations
- Add any additional notes, special configurations, or considerations.
