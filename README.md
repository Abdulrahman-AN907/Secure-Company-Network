# Secure Company Network

## Project Overview
A company network designed and implemented using Cisco Packet Tracer to demonstrate network segmentation, automated IP addressing, inter-VLAN routing, and access control.
## Network Topology
![Network Topology](Network-Topology.png)

## Network Infrastructure
- Cisco 2911 Router
- Cisco Switch
- 4 End Devices (PCs)
- 2 VLANs

## VLAN Configuration

| VLAN | Department | Network | Gateway |
|------|------------|---------|---------|
| 10 | Administration | 192.168.1.0/24 | 192.168.1.1 |
| 20 | Accounting | 192.168.2.0/24 | 192.168.2.1 |

## Technologies Implemented
- VLAN Segmentation
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Inter-VLAN Routing
- DHCP Configuration
- Extended Access Control Lists (ACLs)
- IPv4 Addressing and Subnetting

## Network Security
Extended ACL 100 was implemented to block IP traffic from the Accounting network to the Administration network while permitting other traffic.

## Testing and Verification
- DHCP IP assignment: Successful
- Communication within VLAN 10: Successful
- Communication within VLAN 20: Successful
- Inter-VLAN routing before ACL: Successful
- Restricted traffic after ACL: Successfully blocked
- Router and switch configurations: Saved

## Skills Demonstrated
- Network Design
- Cisco IOS Configuration
- Network Security
- Network Troubleshooting
- IP Address Management
- Connectivity Testing

## Project File
[Download Cisco Packet Tracer Project](Secure-Company-Network.pkt)

## Tools Used
- Cisco Packet Tracer
- Cisco IOS
- GitHub

## Author
Abdulrahman Alzahrani
