# Server
## Netdata
## Kuma
## Technitium
## Adguard
## Dell Poweredge
To manage the temperature and rpm of the fans (so that they are a bit more quite) i created this script. This script allows you to set:
- Test Mode: For collecting data and setting fans to automatic or manual
- Log Output To Console: For displaying the current temp and rpm
- Set different levels for fans based on temperatuur

These are the 2 scripts for both my nodes, when running them on Proxmox as bear metal you don't need to auhenticate to Idrac module. USE AT OWN RISK
[r420-temp](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/scripts/r420-temp.sh)
[r430-temp](https://github.com/zerneo85/Homelab-Configuration-Documentation/blob/main/scripts/r430-temp.sh)