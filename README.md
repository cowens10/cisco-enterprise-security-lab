# Cisco Enterprise Network Security Lab

## Project Overview

A simulated enterprise network designed, configured, and secured using Cisco Packet Tracer. This project demonstrates practical networking, network security, infrastructure administration, and security monitoring skills aligned with Cisco CCNA and cybersecurity operations.

The network implements departmental segmentation, secure administrative access, access control policies, centralized network services, and security event monitoring.

**Project Status:** In Progress — Milestone 4 of 5 Complete

## Network Topology

![Network Topology](screenshots/Network%20Topology.png)

### Infrastructure

- 1 Cisco enterprise router
- 1 core switch
- 3 departmental access switches
- 6 departmental workstations
- 1 centralized network services server
- 1 unauthorized test device for security validation

## Network Segmentation

| VLAN | Department | Subnet | Default Gateway |
|---|---|---|---|
| 10 | Human Resources | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Servers | 192.168.40.0/24 | 192.168.40.1 |
| 99 | Management | 192.168.99.0/24 | 192.168.99.1 |
| 999 | Parking Lot | N/A | N/A |

## Technical Skills Demonstrated

### Networking
- IPv4 addressing and subnetting
- VLAN segmentation and 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- Switch virtual interfaces and management VLANs
- Network connectivity troubleshooting

### Network Security
- SSH-based remote administration
- Standard and extended access control lists
- Sticky MAC address port security
- Unused interface hardening
- Management access restrictions
- Service-specific traffic filtering
- Server attack surface reduction

### Network Services and Security Operations
- Centralized DHCP and DHCP relay
- Internal DNS configuration
- Centralized NTP synchronization
- Centralized Syslog collection
- Security event correlation
- Incident investigation and remediation

## VLANs and Inter-VLAN Routing

Implemented departmental VLANs, configured trunk links with restricted VLAN membership, and established inter-VLAN routing through router subinterfaces.

A dedicated management VLAN separates infrastructure administration from departmental user traffic.

![VLAN Configuration](screenshots/VLAN%20Configuration.png)

![Trunk Configuration](screenshots/Trunk%20Config.png)

![Inter-VLAN Connectivity](screenshots/inter-vlan-connectivity2.png)

## Network Security Hardening

Implemented multiple layers of security to restrict unauthorized access and reduce the network's attack surface.

| Security Control | Implementation |
|---|---|
| Secure Administration | SSHv2 with local authentication; Telnet disabled |
| Port Security | Sticky MAC addresses, maximum one MAC, shutdown violation mode |
| Unused Ports | Assigned to VLAN 999 and administratively disabled |
| Departmental Isolation | Extended ACLs restricting HR and Finance traffic |
| Management Access | SSH restricted to the authorized IT workstation |
| Service Restrictions | Departmental server access limited to approved protocols |
| Server Hardening | Unnecessary services disabled |

### Port Security

![Port Security](screenshots/port-security.png)

### Unused Interface Hardening

![Unused Port Hardening](screenshots/unused-port-hardening.png)

### Management Access Restrictions

![Management Access Restrictions](screenshots/management-access-restrictions.png)

## Centralized Network Services

Server1 (192.168.40.10) provides centralized network services across the enterprise.

| Service | Protocol / Port | Implementation |
|---|---|---|
| DHCP | UDP 67/68 | Centralized address assignment across departmental VLANs |
| DNS | UDP/TCP 53 | Internal hostname resolution |
| NTP | UDP 123 | Time synchronization across all five infrastructure devices |
| Syslog | UDP 514 | Centralized infrastructure and security event collection |

Five departmental workstations receive dynamic IP configurations through DHCP relay. The authorized IT administrative workstation retains a static IP address.

Unnecessary HTTP, HTTPS, FTP, TFTP, and email services were disabled to reduce the server's attack surface.

### DHCP and DNS Validation

![DHCP and DNS Validation](screenshots/dhcp-dns-validation.png)

### NTP Synchronization

Synchronized all five infrastructure devices with a centralized NTP server to support consistent event timestamps and security log correlation.

![NTP Synchronization](screenshots/ntp-synchronization.png)

## Centralized Security Monitoring

Configured the router and all four switches to forward Syslog messages to Server1, enabling centralized visibility into network events and security violations.

### Simulated Security Incident

Conducted a controlled unauthorized device connection to validate preventive security controls and centralized monitoring.

| Investigation Phase | Result |
|---|---|
| Detection | Unauthorized MAC address detected on SW-HR Fa0/1 |
| Prevention | Port security placed the interface into secure-shutdown |
| Monitoring | Security violation and error-disabled events received by Syslog |
| Investigation | Reviewed event severity, interface status, and violation count |
| Classification | True positive — unauthorized device successfully blocked |
| Remediation | Removed unauthorized device and recovered the protected interface |
| Validation | Authorized workstation connectivity restored and recovery events verified |

The investigation demonstrated the relationship between preventive controls, centralized detection, incident analysis, and remediation.

![Centralized Syslog](screenshots/centralized-syslog.png)

## Service-Specific Access Control

Refined the existing extended ACLs to enforce least-privilege access to centralized network services.

Replaced broad server permissions with protocol-specific rules while preserving DHCP functionality, DNS resolution, departmental isolation, and administrative connectivity.

| Destination / Service | HR | Finance |
|---|---|---|
| DHCP | Allowed | Allowed |
| DNS | Allowed | Allowed |
| Server ICMP Echo | Allowed | Allowed |
| Other Server Traffic | Denied | Denied |
| Other Department | Denied | Denied |
| Management VLAN | Denied | Denied |
| IT-Initiated ICMP/TCP Responses | Allowed | Allowed |

Validated both departmental ACLs through 20 functional and security checks, including verification of ACL match counters.

![Service-Specific ACLs](screenshots/service-specific-acls.png)

## Troubleshooting Experience

Throughout the project, identified and resolved several network configuration issues:

- VLAN and trunk configuration mismatches
- Management interface connectivity issues
- ACL wildcard mask and rule ordering errors
- DHCP relay and broadcast filtering issues
- NTP synchronization issues
- Syslog forwarding configuration errors
- Missing DHCP permissions during ACL refinement

## Project Milestones

- [x] Milestone 1 — Network Foundation
- [x] Milestone 2 — VLANs and Inter-VLAN Routing
- [x] Milestone 3 — Network Security Hardening
- [x] Milestone 4 — Network Services and Monitoring
- [ ] Milestone 5 — Security Validation and Final Documentation

## Known Limitations

- Cisco Packet Tracer provides limited simulation of production network infrastructure.
- Extended ACLs provide stateless filtering rather than stateful firewall inspection.
- MAC-based port security and IP-based management restrictions remain susceptible to spoofing.
- Centralized NTP and Syslog rely on a single server.
- NTP is unauthenticated, and traditional Syslog traffic is unencrypted.
- Scheduled DHCP unicast lease renewal has not been independently validated.
- SNMP was evaluated but omitted due to simulation limitations.
- Centralized Syslog provides basic event collection rather than full SIEM functionality.

## Next Steps

- Conduct comprehensive end-to-end security validation.
- Verify security controls and network service availability.
- Evaluate residual security risks and potential improvements.
- Finalize project documentation.
- Publish the completed Packet Tracer project file.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- TCP/IP
- VLANs and 802.1Q
- SSH
- DHCP
- DNS
- NTP
- Syslog
- Standard and Extended ACLs
- GitHub
