# Network Configurations
- DHCP Enabled: No
- IPv4 Address: 172.16.1.5
- Subnet Mask: 255.255.255.0/24
- DNS Server: 172.16.1.12, 172.16.1.13
- Default Gateway: 172.16.1.2

# System Configurations
- Hostname: docker01-kapital
- Domain: kapital.local

### Please be advised that the netplan apply isn't currently working, I'm getting the error `/etc/netplan/00-installer-config.yaml:8:15: Error in network definition: invalid IP family '-1'` which refers to the line `- to: fw01-kapital`. Searching the error has turned up less than helpful results. -Timothy