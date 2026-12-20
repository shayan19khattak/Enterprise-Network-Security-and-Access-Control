# Cisco VLAN, ACL, SSH & Layer 2 Security Lab

A secure enterprise network implemented in Cisco Packet Tracer using VLAN segmentation, Router-on-a-Stick inter-VLAN routing, Standard/Extended/Named ACLs, SSH, and Layer 2 security.

## Topology

| Device | Role | Connection |
|---|---|---|
| R1 (2911) | Inter-VLAN routing, ACL, SSH | Gig0/1 to S1, Gig0/0 to PC4 |
| S1 (2960) | VLANs, trunking, Layer 2 security | Fa0/1, Fa0/2, Fa0/3, Gig0/1 trunk |
| PC1-Admin | Admin department | S1 Fa0/1, VLAN 10 |
| PC2-User | User department | S1 Fa0/2, VLAN 20 |
| PC3-Server | Server department | S1 Fa0/3, VLAN 30 |
| PC4-Outside | External untrusted network | R1 Gig0/0 |



## IP Addressing

| Device | IP Address | Gateway | VLAN |
|---|---|---|---|
| PC1-Admin | 192.168.10.10/24 | 192.168.10.1 | 10 |
| PC2-User | 192.168.20.10/24 | 192.168.20.1 | 20 |
| PC3-Server | 192.168.30.10/24 | 192.168.30.1 | 30 |
| PC4-Outside | 203.0.113.10/24 | 203.0.113.1 | Outside |

## Features Implemented

- VLAN 10 Admin, VLAN 20 User, VLAN 30 Server
- IEEE 802.1Q trunk between S1 and R1
- Router-on-a-Stick inter-VLAN routing
- Standard ACL 10: SSH allowed only from Admin VLAN
- Named ACL SSH-ACL
- Extended Named ACL BLOCK-USER-SERVER: User VLAN blocked from Server VLAN
- SSH with local authentication, Telnet disabled
- Port Security: maximum 1 MAC, sticky learning, restrict violation
- DHCP Snooping on VLAN 10,20,30, trunk port trusted
- PortFast and BPDU Guard on access ports
- Root Guard on trunk port

## Switch S1 Configuration

```cisco
enable
configure terminal
hostname S1
vlan 10
 name ADMIN
vlan 20
 name USER
vlan 30
 name SERVER
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 30
interface gig0/1
 switchport mode trunk
 ip dhcp snooping trust
 spanning-tree guard root
ip dhcp snooping
ip dhcp snooping vlan 10,20,30
interface range fa0/1-3
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree portfast
 spanning-tree bpduguard enable
end
write memory
```

## Router R1 Configuration

```cisco
enable
configure terminal
hostname R1
interface gig0/1
 no shutdown
interface gig0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gig0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gig0/1.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface gig0/0
 ip address 203.0.113.1 255.255.255.0
 no shutdown
ip domain-name lab.local
crypto key generate rsa
username admin secret Admin@123
access-list 10 permit 192.168.10.0 0.0.0.255
access-list 10 deny any
ip access-list standard SSH-ACL
 permit 192.168.10.0 0.0.0.255
 deny any
ip access-list extended BLOCK-USER-SERVER
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
interface gig0/1.20
 ip access-group BLOCK-USER-SERVER in
line vty 0 4
 login local
 transport input ssh
 access-class 10 in
end
write memory
```

Note: After `crypto key generate rsa`, enter modulus `1024`.

## Verification

| Test | Source | Destination | Expected | Result |
|---|---|---|---|---|
| Ping | PC1 Admin | PC2 User | Success | Pass |
| Ping | PC1 Admin | PC3 Server | Success | Pass |
| Ping | PC1 Admin | PC4 Outside | Success | Pass |
| Ping | PC2 User | PC3 Server | Blocked by ACL | Blocked |
| SSH | PC1 Admin | R1 | Success | Pass |
| SSH | PC2 User | R1 | Blocked by ACL | Blocked |
| SSH | PC4 Outside | R1 | Blocked by ACL | Blocked |
| Traceroute | PC1 Admin | PC4 Outside | Via R1 | Pass |

Verification commands on S1: `show vlan brief`, `show interfaces trunk`, `show port-security`, `show ip dhcp snooping`

Verification commands on R1: `show ip interface brief`, `show access-lists`, `show ip ssh`

Test commands on PC: `ping 192.168.30.10`, `tracert 203.0.113.10`, `ssh -l admin 192.168.10.1`





## Tools Used

- Cisco Packet Tracer
- Cisco 2911 Router
- Cisco 2960 Switch



 
LinkedIn: https://www.linkedin.com/in/shayan-adil-khattak-9a5806376/ 
