## IP Addressing Plan

CareNet uses the private block 192.168.50.0/24, divided with VLSM
into six subnets, one per VLAN. Subnets are allocated from largest
to smallest to avoid overlaps and wasted space.

### Design 
- Separate VLANs keep guest, staff, server and management traffic
  in their own broadcast domains. ACLs to restrict traffic between
  them are planned for a later version.
- Each gateway is the first usable address in its subnet.
- Servers and Management use a /28 to leave room for expansion.
- 192.168.50.160 to 192.168.50.255 (96 addresses) is reserved
  for future growth.

### Addressing table
| VLAN | Purpose | Network | Mask | Gateway (first usable) | Last usable | Broadcast |
|---|---|---|---|---|---|---|
| 10 | Guest Wi-Fi | 192.168.50.0/26 | 255.255.255.192 | 192.168.50.1 | 192.168.50.62 | 192.168.50.63 |
| 20 | Clinical staff | 192.168.50.64/27 | 255.255.255.224 | 192.168.50.65 | 192.168.50.94 | 192.168.50.95 |
| 30 | Reception | 192.168.50.96/28 | 255.255.255.240 | 192.168.50.97 | 192.168.50.110 | 192.168.50.111 |
| 40 | Admin | 192.168.50.112/28 | 255.255.255.240 | 192.168.50.113 | 192.168.50.126 | 192.168.50.127 |
| 50 | Servers | 192.168.50.128/28 | 255.255.255.240 | 192.168.50.129 | 192.168.50.142 | 192.168.50.143 |
| 99 | Management | 192.168.50.144/28 | 255.255.255.240 | 192.168.50.145 | 192.168.50.158 | 192.168.50.159 |

### Capacity
| VLAN | Usable | Needed (incl. gateway) | Spare |
|---|---|---|---|
| 10 | 62 | 56 | 6 |
| 20 | 30 | 29 | 1 |
| 30 | 14 | 13 | 1 |
| 40 | 14 | 9 | 5 |
| 50 | 14 | 6 | 8 |
| 99 | 14 | 7 | 7 |

Note: Clinical staff and Reception have only one spare address each.
