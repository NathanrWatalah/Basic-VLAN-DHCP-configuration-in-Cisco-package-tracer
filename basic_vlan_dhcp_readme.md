# Basic VLAN + DHCP Project

## Project Overview

This project demonstrates a small network with **two VLANs** and a **router providing DHCP services**.
It uses a **router-on-a-stick** setup to allow inter-VLAN communication.

- VLAN 10 → Staff PCs
- VLAN 20 → Student PCs
- Switch trunk connects to router
- Router subinterfaces handle DHCP for each VLAN

## Network Topology

PC1, PC2  → VLAN 10
PC3, PC4  → VLAN 20
   |           |
   +--- Switch ---+
         |
     Trunk Port
         |
       Router
   (DHCP & Routing)

## Devices Used

- 1 Router  
- 1 Switch  
- 4 PCs  

## Step-by-Step Instructions

### 1. Create VLANs on Switch
```
enable
configure terminal
vlan 10
name STAFF
exit
vlan 20
name STUDENT
exit
```

### 2. Assign VLANs to PC Ports
```
interface range fa0/1-2
switchport mode access
switchport access vlan 10

interface range fa0/3-4
switchport mode access
switchport access vlan 20
```

### 3. Configure Switch Trunk to Router
```
interface fa0/24
switchport mode trunk
no shutdown
```

### 4. Configure Router Subinterfaces
```
interface g0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0

interface g0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
no shutdown
```

### 5. Configure DHCP on Router
```
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1

ip dhcp pool V10
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8

ip dhcp pool V20
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8
```

### 6. Configure PCs to Use DHCP
- Desktop → IP Configuration → DHCP  
- PCs in VLAN 10 get 192.168.10.x  
- PCs in VLAN 20 get 192.168.20.x  

## Testing

From PC in VLAN 10:
- `ping 192.168.10.1` → should reply  
- `ping 192.168.20.x` → should reply  

From PC in VLAN 20:
- `ping 192.168.20.1` → should reply  
- `ping 192.168.10.x` → should reply  

**Note:** First ping may timeout due to ARP, subsequent pings succeed.

## Key Features

- VLAN segmentation  
- Inter-VLAN routing via router-on-a-stick  
- DHCP server providing IP addresses to VLANs  
- Trunking between switch and router  

## Author

Nathan R Watalah – ICT Student & IT Enthusiast

