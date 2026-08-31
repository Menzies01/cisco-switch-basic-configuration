Cisco Switch Basic Configuration

A foundational Cisco Packet Tracer practical focused on introducing basic switch configuration and management using Cisco IOS.

This was one of my first practical networking exercises during my Information Technology networking coursework. The purpose of the practical was to become familiar with fundamental Cisco switch configuration commands and the basic process of configuring a switch for management, access and basic connectivity.

Objective

The objective of this practical was to develop familiarity with the basic configuration of a Cisco switch, including

Initial switch configuration
Management IP addressing
Console access configuration
VTY line configuration
Login authentication
MOTD banner configuration
Basic network connectivity between switches and end devices
Network Topology

The topology consists of

2 × Cisco Catalyst 2960-24TT switches
2 × PCs
Ethernet connections between the devices
PC-A
  
Switch0
  
  
Switch1
  
PC-B
Technologies and Tools
Cisco Packet Tracer
Cisco IOS
Cisco Catalyst 2960 switches
Ethernet networking
Configuration Tasks
1. Switch Management Interface

The VLAN 1 interface was configured with a management IP address

interface Vlan1
 ip address 192.168.1.1 255.255.255.0

This introduced the concept of assigning an IP address to a switch's management interface.

2. Login Banner

A Message of the Day (MOTD) banner was configured to display an authorised-access warning when accessing the device.

banner motd ^

Unauthorised access strictly prohibited

^

This demonstrated the use of an MOTD banner for device access notifications.

3. Console Line Configuration

The console line was configured with a password and login requirement

line con 0
 password cisco
 login

This introduced basic protection for physical console access to the switch.

4. VTY Line Configuration

The VTY lines were configured to require authentication

line vty 0 4
 password class
 login

line vty 5 15
 password class
 login

This introduced the configuration of Virtual Terminal (VTY) lines used for remote access to Cisco devices.

Note The passwords shown above were used for this academic Packet Tracer laboratory exercise and should not be considered appropriate credentials for a production network.

Key Concepts Practised

This practical provided hands-on experience with

Cisco IOS command-line interface (CLI)
Basic switch configuration
Switch management interfaces
VLAN 1
IPv4 addressing
Console access
VTY lines
Basic device authentication
MOTD banners
Basic network device management
What I Learned

This practical established an early foundation in working with Cisco IOS and network devices.

It introduced me to the structure of Cisco IOS configuration and helped me understand how different access methods, such as console and VTY access, are configured on a network device.

The exercise also provided practical experience with assigning a management IP address to a switch and configuring basic access controls.

Project Files

The repository contains the Cisco Packet Tracer project file

cisco-switch-basic-configuration.pkt

The .pkt file can be opened using Cisco Packet Tracer to inspect the network topology and device configurations.

Screenshots are also included for users who do not have Cisco Packet Tracer available.

Practical Context

This exercise was completed as part of my networking coursework at the University of Eswatini.

It represents an early stage of my practical networking development and serves as a foundation for later networking exercises involving VLANs, routing, network services, security and network design.

Author

Menzisi Dlamini

BSc Information Technology Graduate
University of Eswatini