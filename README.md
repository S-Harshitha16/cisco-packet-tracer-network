# Small Office Network Design (Cisco Packet Tracer)

## Description

This project demonstrates a small office network designed using Cisco Packet Tracer.
The network is divided using VLANs for better performance, security, and management.

## Features

* VLAN 10 – Admin/IT
* VLAN 20 – Finance/HR
* VLAN 30 – Customer Service
* Inter-VLAN Routing
* DHCP Configuration
* Wireless Access Points
  
## Network Topology

![Network Topology](NetworkTopology.png)

## IP Addressing

* VLAN 10 → 192.168.1.0/26
* VLAN 20 → 192.168.1.64/26
* VLAN 30 → 192.168.1.128/26

##  Configuration Commands

### Switch Configuration

```bash
enable
configure terminal
hostname HQ-SW

### VLAN Configuration

```bash
vlan 10
name IT

vlan 20
name HR

vlan 30
name CS

### Router Configuration

```bash
interface g0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.192

### DHCP Configuration

```bash
ip dhcp pool ADMIN
network 192.168.1.0 255.255.255.192
default-router 192.168.1.1
```

##  Tools Used

* Cisco Packet Tracer

## Credit

Inspired by a YouTube networking tutorial. The implementation and setup were done by me.
