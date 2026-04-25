# Hospital Network Design using VLAN

## Overview
This project implements a hospital network using VLANs in Cisco Packet Tracer.  
Different hospital departments are separated into VLANs to organize communication, reduce network traffic, and improve security.

## Departments and VLANs
- VLAN 10 → Reception → 192.168.10.0/24  
- VLAN 20 → OPD → 192.168.20.0/24  
- VLAN 30 → Pharmacy → 192.168.30.0/24  
- VLAN 40 → Billing → 192.168.40.0/24  
- VLAN 50 → Administration → 192.168.50.0/24  

## What is implemented
- VLAN segmentation for each department  
- Inter-VLAN communication using Router-on-a-Stick  
- Trunk links using IEEE 802.1Q  
- Wired devices (PCs, printers) connected to switches  
- Wireless access points for mobile devices  
- Basic connectivity testing using ping  

## Network structure
- Each department has its own switch  
- All switches are connected to a central switch  
- A router is used to enable communication between VLANs  

## Workflow (Simplified)
- Same VLAN → devices communicate directly through switch  
- Different VLAN → traffic goes through router and then to destination  

## Tools Used
- Cisco Packet Tracer  
- VLAN configuration  
- IPv4 addressing  
- Routing (Inter-VLAN)  

## Files
- Packet Tracer file (.pkt)  
- Project documentation  

## Purpose
To understand how a hospital network can be structured using VLANs for better organization, communication, and basic security.

## Note
This is a simulation-based project for learning networking concepts.
