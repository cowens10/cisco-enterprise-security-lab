# Cisco Enterprise Network Security Lab

## Project Overview

A simulated enterprise network built in Cisco Packet Tracer to demonstrate practical networking, infrastructure administration, and network security skills aligned with the Cisco CCNA certification.

The project focuses on departmental network segmentation, secure device administration, access control, network hardening, and security monitoring.

## Network Topology

![Network Topology](screenshots/Network%20Topology.png)

## Network Infrastructure

- 1 Cisco router
- 4 Cisco switches
- 6 departmental workstations
- 1 enterprise server
- 6 VLANs, including an isolated parking lot VLAN

## VLAN and IP Addressing

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | Human Resources | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 999 | Parking Lot | N/A | N/A |

## Technical Skills Demonstrated

- IPv4 addressing and subnetting
- VLAN segmentation and 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- Switch Virtual Interfaces (SVIs)
- Secure remote administration using SSHv2
- Switch port security and sticky MAC learning
- Standard and extended Access Control Lists (ACLs)
- Management plane security
- Network troubleshooting and security validation

## VLANs and Inter-VLAN Routing

Implemented departmental VLANs, configured trunk connections, established inter-VLAN routing, and deployed a dedicated management VLAN for network infrastructure.

### VLAN Configuration

![VLAN Configuration](screenshots/VLAN%20Configuration.png)

### Trunk Configuration

![Trunk Configuration](screenshots/Trunk%20Config.png)

### Connectivity Validation

![Inter-VLAN Connectivity](screenshots/inter-vlan-connectivity2.png)

### Management VLAN Connectivity

![Management Connectivity](screenshots/management-connectivity.png)

## Network Security Hardening

Implemented layered security controls to reduce unauthorized access, lateral movement, and management plane exposure.

| Security Control | Implementation |
|---|---|
| Secure Administration | SSHv2, local authentication, session timeouts, and disabled Telnet |
| Port Security | Sticky MAC learning, single-MAC limits, and violation shutdown on seven endpoint interfaces |
| Unused Port Hardening | 90 unused interfaces administratively disabled and assigned to VLAN 999 |
| Extended ACLs | Restricted unauthorized departmental traffic while preserving legitimate server access and IT troubleshooting |
| Management Access | Standard ACLs applied to VTY lines across all five infrastructure devices |

### Switch Port Security

![Port Security](screenshots/port-security.png)

### Unused Port Hardening

![Unused Port Hardening](screenshots/unused-port-hardening.png)

### Extended ACL Configuration

![Extended ACL Configuration](screenshots/extended-acl-configuration.png)

### Management Access Validation

![Management Access Restrictions](screenshots/management-access-restrictions.png)

## Security Validation

Successfully tested and verified:

- Unauthorized device detection and interface recovery.
- Departmental traffic isolation through extended ACLs.
- Legitimate enterprise server connectivity.
- IT troubleshooting connectivity.
- Authorized and unauthorized SSH access.
- ACL match counters and configuration persistence.

Conducted a comprehensive security configuration audit across all five infrastructure devices.

## Troubleshooting and Lessons Learned

Resolved VLAN connectivity issues, trunk configuration mismatches, management interface connectivity problems, port security violations, and ACL wildcard mask errors.

These challenges reinforced the importance of systematic troubleshooting, ACL rule ordering, configuration verification, defense in depth, and least privilege.

## Project Milestones

- [x] Milestone 1 — Network Foundation
- [x] Milestone 2 — VLANs and Inter-VLAN Routing
- [x] Milestone 3 — Network Security Hardening
- [ ] Milestone 4 — Network Services and Monitoring
- [ ] Milestone 5 — Security Validation and Final Documentation

## Current Limitations

The network currently uses stateless ACL filtering, MAC-based port security, and source IP-based management restrictions. These controls demonstrate foundational enterprise security concepts but do not replace stateful firewalls, 802.1X authentication, or centralized identity management.

## Next Steps

- Implement centralized DHCP and DNS services.
- Configure centralized logging and network monitoring.
- Refine service-specific access restrictions.
- Conduct final enterprise security validation.
- Publish the completed Packet Tracer project file.

## Tools and Technologies

Cisco Packet Tracer | Cisco IOS | IPv4 | VLANs | 802.1Q | SSH | ACLs | Port Security
