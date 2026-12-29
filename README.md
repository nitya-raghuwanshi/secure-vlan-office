# Secure VLAN Office (Cisco Packet Tracer)

## Problem
Guests on an office network should not be able to reach HR or IT computers.

## Topology
<img width="701" height="383" alt="Screenshot 2026-12-29 224411" src="https://github.com/user-attachments/assets/b1a2cb42-499a-42d1-a5fe-9d3a9a8ff768" />


Devices: 1 Cisco 2911 router, 1 Cisco 2960 switch, 6 PCs

## IP plan
| VLAN | Department | Switch ports | PC addresses | Gateway |
|---|---|---|---|---|
| 10 | HR | Fa0/1-2 | 192.168.10.2-3 | 192.168.10.1 |
| 20 | IT | Fa0/3-4 | 192.168.20.2-3 | 192.168.20.1 |
| 30 | Guest | Fa0/5-6 | 192.168.30.2-3 | 192.168.30.1 |

## What I configured
- VLANs and access ports
- 802.1Q trunk between switch and router
- Inter-VLAN routing (router-on-a-stick)
- ACL blocking Guest from HR and IT

## Test results
| Test | Result |
|---|---|
| HR to IT | Allowed |
| Guest to HR | Blocked |
| Guest to IT | Blocked |

### Before the ACL
<img width="519" height="278" alt="Before" src="https://github.com/user-attachments/assets/0f22b782-3287-47b4-be38-57fa45c4c104" />


### After the ACL
<img width="430" height="266" alt="After" src="https://github.com/user-attachments/assets/942adda3-6acd-41b7-a982-25e525b552d3" />


## What broke and how I fixed it
My Guest PC had an HR IP address and no default gateway.
I found it by checking IP settings and pinging step by step.

## What I learned
- A green link does not mean the IP settings are correct.
- VLANs separate networks, but routing can reconnect them.
- ACLs control which traffic is allowed between them.

## Next steps
Port security, SSH and DHCP snooping
