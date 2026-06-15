<div align="center">

# 🔄 HSRP — Hot Standby Router Protocol Lab

### Gateway Redundancy | Active/Standby Election | Interface Tracking | ISP Failover

![Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![HSRP](https://img.shields.io/badge/Protocol-HSRP-0F6E56?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/Lab-EVE--NG-333333?style=for-the-badge)
![HA](https://img.shields.io/badge/HA-Active%2FStandby-FF8300?style=for-the-badge)
![UDP](https://img.shields.io/badge/UDP-Port%201985-533AB7?style=for-the-badge)

**Author:** Anurag Mishra — Solution Architect — IT & Security
📍 Hyderabad, India | [LinkedIn](https://www.linkedin.com/in/anuragmishra6) | [GitHub](https://github.com/anuragmlocaladdress)

</div>

---

## 🗺️ Lab Topology

<img width="1466" height="802" alt="image" src="https://github.com/user-attachments/assets/7277c1c1-89a5-41ee-a0fc-115610ee9f66" />


---

## 📋 Table of Contents

1. [Why HSRP — Real World Problem](#1--why-hsrp--real-world-problem)
2. [What is HSRP](#2--what-is-hsrp)
3. [HSRP Key Parameters](#3--hsrp-key-parameters)
4. [HSRP States](#4--hsrp-states)
5. [Election Process](#5--election-process)
6. [Phase 1 — Basic HSRP Configuration](#6--phase-1--basic-hsrp-configuration)
7. [Phase 2 — Interface Tracking](#7--phase-2--interface-tracking)
8. [Phase 3 — IP SLA Route Tracking](#8--phase-3--ip-sla-route-tracking)
9. [Phase 4 — Verification Commands](#9--phase-4--verification-commands)
10. [How It All Works Together](#10--how-it-all-works-together)
11. [Lessons Learned & Common Issues](#11--lessons-learned--common-issues)

---

## 1. 🧠 Why HSRP — Real World Problem

Every company needs internet connectivity provided by an ISP. A single ISP link is a **single point of failure** — if that link goes down, users lose internet access completely.

The obvious solution is to add a second ISP link. But here's the problem:

```
ISP 1 (TATA)    → Router 1 → Gateway 192.168.1.1  (8 Mbps)
ISP 2 (Airtel)  → Router 2 → Gateway 192.168.1.2  (1 Mbps)
```

You **cannot assign two default gateways** to LAN users. If you set `192.168.1.1` as the gateway and TATA goes down — the user has no internet even though Airtel is up. To use Airtel you'd have to manually change the default gateway on every single user PC to `192.168.1.2` — and then change it back when TATA recovers. This is not scalable.

**HSRP solves this by aggregating multiple physical gateways into one single virtual gateway:**

```
ISP 1 (TATA)   → Router 1 → 192.168.1.1  ┐
                                           ├── Virtual Gateway: 192.168.1.100
ISP 2 (Airtel) → Router 2 → 192.168.1.2  ┘
```

All users point to `192.168.1.100` as their default gateway. HSRP automatically moves this virtual IP between routers based on which is active — no manual intervention needed.

---

## 2. 💡 What is HSRP

**HSRP (Hot Standby Router Protocol)** is a Cisco proprietary First Hop Redundancy Protocol (FHRP) that provides gateway redundancy by allowing multiple routers to share a single virtual IP and virtual MAC address.

| Property | Detail |
|---|---|
| Developed by | Cisco (proprietary) |
| Purpose | Gateway redundancy / High Availability |
| Transport | UDP Port **1985** |
| Multicast (v1) | 224.0.0.2 |
| Multicast (v2) | 224.0.0.102 |
| Virtual MAC (v1) | `0000.0c07.acXX` (XX = group number) |
| Hello Timer | 3 seconds |
| Hold Timer | 10 seconds |
| Default Priority | 100 (range 0–255) |
| Default Preempt | Disabled on Active router |
| Max Groups | 0–255 |
| Authentication | Plain text or MD5 |
| Default Decrement | 10 (when tracked interface goes down) |

---

## 3. 📊 HSRP Key Parameters

### Priority
Determines which router becomes Active. Higher priority wins. Default is 100 for all routers.

```
Router 1 → Priority 110  → Active   (highest speed link — 8 Mbps)
Router 2 → Priority 105  → Standby  (medium speed — 4 Mbps)
Router 3 → Priority 100  → Listen   (slowest link — 1 Mbps)
```

### Preempt
By default, once a router becomes Active it stays Active forever — even if a higher priority router recovers. `preempt` allows a router to reclaim the Active role when it comes back up.

> ⚠️ **Important:** Preemption is disabled by default on Active routers but **enabled by default on Standby and Listen state routers.**

### Timers
```bash
! Default — Hello every 3 sec, Hold for 10 sec
standby 1 timers 3 10

! Custom — Hello every 1 sec, Hold for 3 sec (faster failover)
standby 1 timers 1 3
```

---

## 4. 🔄 HSRP States

| State | Description |
|---|---|
| **Disabled** | Device not yet ready to participate in HSRP |
| **Init** | First state when HSRP starts — just enabled on interface |
| **Listen** | Knows the virtual IP, listening for hello messages from other routers |
| **Speak** | Sending hello messages, participating in Active/Standby election |
| **Standby** | Lost the election but monitoring Active — takes over if Active fails |
| **Active** | Wins the election — forwards traffic for the virtual IP |

> 💡 For one HSRP group — only **one router can be Active** and **one router can be Standby.** All remaining routers stay in **Listen** state.

---

## 5. 🗳️ Election Process

### How Election Works

All routers send Hello messages to each other via multicast. The Hello message contains:

```
┌─────────────────────────────────────────────┐
│  HSRP Hello Message                         │
│  Priority: 110                              │
│  IP Address: 192.168.1.1                    │
│                                             │
│  → UDP Header (Destination Port: 1985)      │
│  → IP Header (Destination: 224.0.0.2)       │
│  → Ethernet (Destination: Multicast MAC)    │
└─────────────────────────────────────────────┘
```

### Election Criteria

```
1st → Highest Priority wins Active
2nd → If priority is equal → Highest IP Address wins
```

### Election Rules

| Scenario | Result |
|---|---|
| All routers have same priority (default 100) | Highest IP = Active |
| Priority manually set | Highest priority = Active |
| Router becomes Active with preempt disabled | Stays Active forever — no re-election even if higher priority router recovers |
| Router becomes Active with preempt enabled | Higher priority router can reclaim Active role after recovery |
| HSRP enabled on R1 → wait 10 sec → no other router configured | R1 becomes Active regardless of IP address |
| HSRP configured on all routers within 10 sec | Proper election happens — highest priority/IP wins |

---

## 6. ⚙️ Phase 1 — Basic HSRP Configuration

### Network Details

| Device | Interface | Physical IP | Role |
|---|---|---|---|
| Router 1 | Gi0/1 | 192.168.1.1/24 | Active (Priority 110) |
| Router 2 | Gi0/1 | 192.168.1.2/24 | Standby (Priority 105) |
| Router 3 | Gi0/1 | 192.168.1.3/24 | Listen (Default 100) |
| Virtual IP | — | 192.168.1.100 | User Default Gateway |

### Router 1 — Active Router

```bash
enable
configure terminal

interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown

 ! Configure HSRP group 1 with virtual IP
 standby 1 ip 192.168.1.100

 ! Set highest priority to win Active election
 standby 1 priority 110

 ! Enable preempt so R1 reclaims Active after recovery
 standby 1 preempt

exit
```

### Router 2 — Standby Router

```bash
enable
configure terminal

interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 no shutdown

 standby 1 ip 192.168.1.100
 standby 1 priority 105
 standby 1 preempt

exit
```

### Router 3 — Listen Router

```bash
enable
configure terminal

interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 no shutdown

 standby 1 ip 192.168.1.100

 ! Default priority 100 — will be Listen state
 standby 1 preempt

exit
```

> ✅ Basic HSRP configured — Virtual IP 192.168.1.100 is Active on Router 1

---

## 7. ⚙️ Phase 2 — Interface Tracking

### The Problem Without Tracking

HSRP only monitors the LAN interface (Gi0/1) by default. If the **WAN interface (Gi0/0) goes down** — the ISP link is lost but HSRP doesn't know. Router 1 still holds the Active role even though it has no internet connectivity. Users get no internet even though Router 2 or Router 3 has a working ISP link.

### Solution — Track the WAN Interface

When the WAN interface goes down, automatically decrement the HSRP priority so another router takes over as Active.

```bash
! Router 1 — Track WAN interface Gi0/0
! If Gi0/0 goes down → priority drops by 10 (110 - 10 = 100)
! Router 2 at 105 > 100 → Router 2 takes Active role
enable
configure terminal

interface GigabitEthernet0/1
 standby 1 track GigabitEthernet0/0 10

exit
```

```bash
! Router 2
enable
configure terminal

interface GigabitEthernet0/1
 standby 1 track GigabitEthernet0/0 10

exit
```

```bash
! Router 3
enable
configure terminal

interface GigabitEthernet0/1
 standby 1 track GigabitEthernet0/0 10

exit
```

> ✅ Now if ISP link goes down on any router — that router's HSRP priority automatically decrements and the best available router takes over as Active

---

## 8. ⚙️ Phase 3 — IP SLA Route Tracking

### The Problem With Interface Tracking

Interface tracking only monitors the **physical interface** — not actual internet reachability. The physical link could be up but the ISP could have a routing issue. With interface tracking alone, HSRP won't failover in that case.

### Solution — Track External IP Reachability

Use **IP SLA** to continuously ping an external IP (e.g., 8.8.8.8). If the ping fails, HSRP failover is triggered — more reliable than interface tracking alone.

```bash
! Router 1 — Track reachability to Google DNS 8.8.8.8
enable
configure terminal

! Create an IP SLA that tracks route reachability to 8.8.8.8
track 10 ip route 8.8.8.8 255.255.255.255 reachability
exit

interface GigabitEthernet0/1
 ! Decrement priority by 30 if 8.8.8.8 becomes unreachable
 ! 110 - 30 = 80 → well below Router 2's 105 → Router 2 takes over
 standby 1 track 10 decrement 30

exit
```

> 💡 **Why decrement by 30?** To ensure the priority drop is significant enough to trigger failover. With priority 110 and decrement 30 → drops to 80, which is below Router 2 at 105 and Router 3 at 100.

---

## 9. 🔍 Phase 4 — Verification Commands

### Check HSRP Status

```bash
! Quick summary of all HSRP groups
show standby brief

! Detailed HSRP info for all interfaces
show standby

! Specific group
show standby GigabitEthernet0/1
```

### Expected Output — `show standby brief`

```
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gi0/1       1    110 P Active   local           192.168.1.2     192.168.1.100
```

| Field | Expected Value |
|---|---|
| R1 State | Active |
| R2 State | Standby |
| R3 State | Listen |
| Virtual IP | 192.168.1.100 |
| Active router | 192.168.1.1 (highest priority) |

### Check Tracking

```bash
show track
show track brief
show standby | include track
```

### Verify Failover — Simulate WAN Failure

```bash
! On Router 1 — bring down WAN interface
interface GigabitEthernet0/0
 shutdown

! Then verify HSRP moved to Router 2
show standby brief
! R2 should now show Active
```

### Check Timer Settings

```bash
show standby | include timer
```

---

## 10. 🔄 How It All Works Together

```
LAN Users (Default Gateway: 192.168.1.100)
            |
            ▼
    ┌───────────────────────────────────────┐
    │      HSRP Virtual IP: 192.168.1.100   │
    └───────────────────────────────────────┘
            |              |              |
            ▼              ▼              ▼
        Router 1       Router 2       Router 3
    192.168.1.1    192.168.1.2    192.168.1.3
    Priority 110   Priority 105   Priority 100
       ACTIVE        STANDBY        LISTEN
    ISP1 8Mbps     ISP2 4Mbps     ISP3 1Mbps

Normal Operation:
  All user traffic → R1 (Active) → ISP1 (8Mbps)

R1 WAN fails → priority drops 110-10=100:
  R2 (105) > R1 (100) → R2 becomes Active
  All user traffic → R2 → ISP2

R1 WAN recovers + preempt enabled:
  R1 priority back to 110 > R2 (105)
  R1 reclaims Active role automatically
  No manual intervention needed ✅
```

---

## 11. ⚠️ Lessons Learned & Common Issues

| # | Symptom | Root Cause | Fix |
|---|---|---|---|
| 1 | Higher priority router not becoming Active | Preempt not configured | Add `standby 1 preempt` on the higher priority router |
| 2 | Failover not happening when WAN goes down | Interface tracking not configured | Add `standby 1 track Gi0/0 10` |
| 3 | Wrong router is Active after configuration | HSRP enabled on R1 first and waited >10 sec | Configure all routers within 10 sec or enable preempt |
| 4 | Active router not recovering after reload | Preempt disabled (default) | Enable `standby 1 preempt` on intended Active router |
| 5 | ISP failure not triggering HSRP failover | Physical interface still up — ISP routing issue | Use IP SLA tracking instead of interface tracking |
| 6 | Priority decrement not enough for failover | Decrement value too low | Increase decrement — ensure dropped priority is below standby router |
| 7 | HSRP flapping continuously | Hello/Hold timer mismatch between routers | Ensure same timers on all routers in the group |
| 8 | Virtual IP not reachable from LAN | Virtual IP not in same subnet as physical IPs | Verify all IPs including VIP are in the same /24 subnet |

---

## 📚 References

- [Cisco HSRP Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/xe-16/fhp-xe-16-book/fhp-hsrp.html)
- [HSRP vs VRRP vs GLBP Comparison](https://www.cisco.com/c/en/us/support/docs/ip/hot-standby-router-protocol-hsrp/9234-hsrpguidetoc.html)
- [Cisco IP SLA Configuration Guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/xe-16/sla-xe-16-book.html)

---

<div align="center">

**Anurag Mishra** — Solution Architect — IT & Security
📍 Hyderabad, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anuragmishra6)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-333?style=for-the-badge&logo=github&logoColor=white)](https://github.com/anuragmlocaladdress)

*All configurations are from a lab environment. Sanitize IPs and credentials before production use.*

</div>
