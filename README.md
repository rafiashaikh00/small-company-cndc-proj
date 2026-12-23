# Small Office Interdepartmental Communication and Secure Network Management System

## Project Overview

This project is a Cisco Packet Tracer-based network simulation for a fictional company named **ABC Solutions**.

The purpose of this project is to establish communication between different departments while maintaining network segmentation and controlled access to departmental servers.

## Departments

- Human Resources (HR)
- Finance
- Sales
- Administration
- Servers

## Technologies and Concepts Used

- Cisco Packet Tracer
- VLAN Configuration
- Inter-VLAN Routing
- Router-on-a-Stick
- DHCP
- DNS
- Email Services (SMTP and POP3)
- HTTP Web Services
- Extended Access Control Lists (ACLs)
- Switch Port Security
- Sticky MAC Address Learning

## Network Design

The network consists of:

- 1 Cisco 2911 Router
- 1 Cisco 2960 Switch
- 12 PCs
- 3 Servers

### VLAN and IP Addressing

| Department | VLAN | Network |
|---|---:|---|
| HR | 10 | 192.168.10.0/24 |
| Finance | 20 | 192.168.20.0/24 |
| Sales | 30 | 192.168.30.0/24 |
| Admin | 40 | 192.168.40.0/24 |
| Servers | 50 | 192.168.50.0/24 |

## Server Configuration

- Main Server: 192.168.50.10
- HR Server: 192.168.50.20
- Finance Server: 192.168.50.30

The Main Server provides DHCP, DNS, Email and company website services. The HR and Finance servers host their respective departmental websites.

## Security Implementation

Extended ACLs control access to the HR and Finance departmental servers.

Switch Port Security is configured on employee access ports using sticky MAC addresses, with a maximum of one secure MAC address per port.

## Project File

The Cisco Packet Tracer project file is:

`ABC_Solutions_CNDC_Project.pkt`

Download the `.pkt` file from this repository and open it using Cisco Packet Tracer.

## Purpose

This project demonstrates practical understanding of network design, departmental segmentation, communication, server services and basic network security using Cisco Packet Tracer.
