
# Cisco Enterprise Network Security Lab

## Project Overview

A simulated enterprise network designed, implemented, secured, and validated using Cisco Packet Tracer. This project demonstrates hands-on experience in network engineering, infrastructure administration, network security, and security operations.

The network incorporates departmental segmentation, secure administrative access, least-privilege access controls, centralized network services, and security event monitoring.

**Project Status:** Complete — All 5 Milestones Finished

**Final Validation:** 32/32 Acceptance Checks Passed

## Network Topology

![Network Topology](screenshots/Network%20Topology.png)

### Infrastructure

- 1 enterprise router
- 1 core switch
- 3 departmental access switches
- 6 departmental workstations
- 1 centralized network services server
- 1 unauthorized test device for security validation

## Network Architecture

| VLAN | Department | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Human Resources | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 999 | Parking Lot | N/A | N/A |

The network uses a hierarchical switching architecture with router-on-a-stick inter-VLAN routing, restricted 802.1Q trunk links, and a dedicated management VLAN.

![VLAN Configuration](screenshots/VLAN%20Configuration.png)

![Trunk Configuration](screenshots/Trunk%20Config.png)

![Inter-VLAN Connectivity](screenshots/inter-vlan-connectivity2.png)

## Technical Skills Demonstrated

| Networking | Network Security | Security Operations |
|---|---|---|
| IPv4 addressing and subnetting | Standard and extended ACLs | Centralized Syslog |
| VLAN segmentation | SSH hardening | Security event analysis |
| 802.1Q trunking | Port security | Incident investigation |
| Inter-VLAN routing | Management access restrictions | Incident remediation |
| DHCP relay | Least-privilege access control | Security control validation |
| DNS and NTP | Server hardening | Residual risk assessment |

## Network Security Implementation

Implemented layered security controls to restrict unauthorized access, enforce departmental isolation, and reduce the network's attack surface.

| Security Control | Implementation |
|---|---|
| Secure Administration | SSHv2 with local authentication and disabled Telnet access |
| Port Security | Sticky MAC addresses, one MAC per protected interface, and shutdown violation mode |
| Unused Interface Hardening | 90 unused interfaces assigned to VLAN 999 and administratively disabled |
| Departmental Isolation | Extended ACLs restricting unauthorized HR and Finance traffic |
| Management Access | SSH access restricted to a designated IT administrative workstation |
| Service-Specific Filtering | Departmental access to the server limited to approved protocols |
| Server Hardening | Unnecessary network services disabled |

### Port Security

Configured port security across seven endpoint-facing interfaces to prevent unauthorized device connections.

![Port Security](screenshots/port-security.png)

### Unused Interface Hardening

Isolated and disabled unused switch interfaces to reduce opportunities for unauthorized physical network access.

![Unused Port Hardening](screenshots/unused-port-hardening.png)

### Management Access Restrictions

Restricted remote administrative access to a designated IT workstation using standard ACLs applied to VTY lines.

![Management Access Restrictions](screenshots/management-access-restrictions.png)

## Centralized Network Services

Configured a centralized server at 192.168.40.10 to provide essential network services.

| Service | Protocol / Port | Purpose |
|---|---|---|
| DHCP | UDP 67/68 | Dynamic IP assignment across departmental VLANs |
| DNS | UDP/TCP 53 | Internal hostname resolution |
| NTP | UDP 123 | Consistent infrastructure timestamps |
| Syslog | UDP 514 | Centralized network and security event collection |

Five departmental workstations receive dynamic IP configurations through DHCP relay, while the designated administrative workstation retains a static IP address.

All five infrastructure devices synchronize with the centralized NTP server and forward Syslog messages to Server1.

Unnecessary HTTP, HTTPS, FTP, TFTP, and email services were disabled to reduce the server's attack surface.

### DHCP and DNS Validation

![DHCP and DNS Validation](screenshots/dhcp-dns-validation.png)

### NTP Synchronization

![NTP Synchronization](screenshots/ntp-synchronization.png)

## Service-Specific Access Control

Refined departmental ACLs to replace broad server permissions with protocol-specific access rules while maintaining essential network functionality.

| Destination / Service | HR | Finance |
|---|---|---|
| DHCP | Allowed | Allowed |
| DNS | Allowed | Allowed |
| Server ICMP Echo | Allowed | Allowed |
| Other Server Traffic | Denied | Denied |
| Other Restricted Department | Denied | Denied |
| IT-Initiated ICMP/TCP Responses | Allowed | Allowed |
| Management VLAN | Denied | Denied |

Validated both departmental ACLs through 20 functional and security checks, including ACL match counter verification.

![Service-Specific ACLs](screenshots/service-specific-acls.png)

## Security Monitoring and Incident Investigation

Conducted a controlled unauthorized device connection to evaluate port security enforcement and centralized security monitoring.

### Simulated Incident: Unauthorized Network Device

| Investigation Phase | Result |
|---|---|
| Detection | Unauthorized MAC address detected on SW-HR Fa0/1 |
| Prevention | Port security placed the interface into secure-shutdown |
| Monitoring | Security violation and error-disabled events received by Syslog |
| Investigation | Reviewed event severity, interface status, and violation counters |
| Classification | True positive — unauthorized device blocked |
| Remediation | Removed unauthorized device and recovered the interface |
| Recovery | Authorized connectivity restored and recovery events verified |

This exercise demonstrated the relationship between preventive security controls, centralized event collection, incident investigation, and remediation.

![Centralized Syslog](screenshots/centralized-syslog.png)

## Final Security Validation

Conducted a final acceptance assessment to verify infrastructure functionality, security control effectiveness, and network service availability.

| Assessment Category | Checks Passed |
|---|---:|
| Infrastructure and Connectivity | 12/12 |
| Security Control Validation | 11/11 |
| Network Services and Monitoring | 9/9 |
| **Total** | **32/32** |

All defined acceptance checks passed. Eight residual risks were also identified and assessed, with recommended mitigations documented for future production improvements.

[View Full Security Validation and Risk Assessment](SECURITY-VALIDATION.md)

## Troubleshooting Experience

Identified and resolved configuration issues throughout the project, including:

- VLAN and trunk configuration mismatches
- Management interface connectivity issues
- ACL wildcard mask and rule ordering errors
- DHCP relay and broadcast filtering issues
- NTP synchronization issues
- Syslog forwarding configuration errors

These challenges strengthened practical troubleshooting skills and reinforced a structured approach to network diagnostics and security validation.

## Project Milestones

- [x] Milestone 1 — Network Foundation
- [x] Milestone 2 — VLANs and Inter-VLAN Routing
- [x] Milestone 3 — Network Security Hardening
- [x] Milestone 4 — Network Services and Monitoring
- [x] Milestone 5 — Security Validation and Final Documentation

## Known Limitations

- Extended ACLs provide stateless filtering rather than stateful firewall inspection.
- MAC-based port security and IP-based access restrictions remain susceptible to spoofing.
- Centralized infrastructure introduces single points of failure.
- Traditional Syslog is unencrypted, and NTP is unauthenticated.
- Scheduled DHCP unicast lease renewal was not independently validated.
- SNMP was evaluated but omitted due to simulation limitations.
- Testing was limited to a simulated environment and defined acceptance requirements.

## Future Enhancements

Potential production-oriented improvements include:

- Stateful firewall implementation
- SIEM integration and automated alerting
- 802.1X network access control
- DHCP snooping and IP Source Guard
- Infrastructure redundancy and failover
- Additional network microsegmentation
- Secure logging and authenticated time synchronization

## Project File

The completed Cisco Packet Tracer project is available for download, inspection, and testing.

[Download Cisco Enterprise Network Security Lab (.pkt)](packet-tracer/cisco-enterprise-security-lab.pkt)

## Tools and Technologies

Cisco Packet Tracer | Cisco IOS | TCP/IP | VLANs | 802.1Q | SSH | ACLs | DHCP | DNS | NTP | Syslog | GitHub
