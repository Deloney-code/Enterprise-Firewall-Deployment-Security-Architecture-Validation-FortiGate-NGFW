# 🛡️ Enterprise Firewall Deployment & Security Architecture Validation

### FortiGate NGFW — Zone Policies · IPS · Deep Packet Inspection

![](https://img.shields.io/badge/Platform-FortiGate%20VM%20v7.6.6-EE3124?style=flat-square)
![](https://img.shields.io/badge/IDS-Suricata-EF3B2D?style=flat-square)
![](https://img.shields.io/badge/Firewall-UFW%20%7C%20iptables-orange?style=flat-square)
![](https://img.shields.io/badge/PKI-OpenSSL-721817?style=flat-square)
![](https://img.shields.io/badge/Discovery-Firewall%20Bypass-red?style=flat-square)
![](https://img.shields.io/badge/Status-COMPLETE-brightgreen?style=flat-square)

---

## The Problem This Engagement Addresses

An enterprise firewall provides zero protection if
traffic bypasses it.

Organizations spend significant budget on perimeter
security  FortiGate licences alone cost thousands
of dollars annually yet misconfigured routing,
virtual switch behaviour, or shadow network segments
can render the entire investment worthless while
generating no alerts and showing no visible signs
of failure.

The firewall shows green. Policies are configured.
IPS is active. And traffic is flowing freely to
the internet without touching a single rule.

This is not a theoretical risk. It happens in
production environments with misconfigured hypervisor
networks, dual homed servers, legacy network segments
added without firewall policy updates, and shadow IT
devices with direct internet access.

This engagement simulated exactly that scenario 
and discovered it.

---

## Engagement At A Glance

| | |
|---|---|
| **Platform** | FortiGate VM v7.6.6 (current enterprise release) |
| **Firewall Type** | Next-Generation Firewall (NGFW) with UTM |
| **Environment** | VMware Workstation — 3-VM isolated lab |
| **Methodology** | Enterprise deployment → validation → hardening |
| **Hurdles Documented** | 9 — all with root cause and resolution |
| **Completion** | 14/16 objectives — 2 blocked by vendor licence restriction |
| **Critical Discovery** | Firewall bypass via VMware virtual switch routing |

---

## Network Topology

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   KALI LINUX                    UBUNTU SERVER               │
│   192.168.116.148               10.10.10.128                │
│   WAN / Attacker side           LAN / Protected server      │
│                                                             │
│          │                              │                   │
│          │ VMnet8 (NAT)                 │ VMnet1 (Host-only) │
│          │                              │                   │
│   ┌──────┴──────────────────────────────┴──────┐            │
│   │           FORTIGATE VM v7.6.6              │            │
│   │                                            │            │
│   │  port1 (WAN): 192.168.116.152              │            │
│   │  port2 (LAN): 10.10.10.1                   │            │
│   │                                            │            │
│   │  Zone: WAN ←→ Zone: LAN                    │            │
│   │  IPS Sensor: corporate_sensor              │            │
│   │  Remote syslog → Kali:514                  │            │
│   └────────────────────────────────────────────┘            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Why FortiGate Specifically

FortiGate is not a hobbyist tool. It is the
enterprise firewall platform deployed by banks,
government agencies, hospitals, and Fortune 500
companies globally. Fortinet holds the largest
market share in enterprise network security.

Understanding FortiGate is not optional for a
cloud or enterprise security engineer — it is
a baseline expectation.

The evaluation version used here is the same
codebase as the production platform. The CLI
syntax, zone architecture, policy logic, and
IPS configuration are identical. The only
restrictions are policy count limits and
SSL VPN daemon activation.

---

## The Critical Discovery — Firewall Bypass

This is the most important finding in the
entire engagement. It was not in the lab manual.
It was not expected. It revealed a fundamental
security architecture failure.

**What happened:**

IPS validation required generating traffic from
Ubuntu through FortiGate to trigger signature
detection. The expected flow was:

```
Ubuntu → FortiGate port2 → IPS inspection → Internet
```

After running `curl http://testmyids.com` from
Ubuntu and receiving the expected response, I
checked FortiGate IPS logs. Zero new entries.

**Diagnosis using FortiGate's packet sniffer:**

```bash
diagnose sniffer packet port2 'host 10.10.10.128' 4
```

Result: **ZERO packets captured on port2.**

Ubuntu was reaching the internet successfully
but not a single packet was passing through
FortiGate's interface.

**Root cause identified:**

VMware's VMnet1 virtual switch was routing
Ubuntu's traffic through its own internal NAT
engine — completely bypassing FortiGate. The
firewall was in place, powered on, and correctly
configured. But the network path never reached it.

```
ACTUAL traffic path:
Ubuntu → VMware VMnet1 virtual switch → VMware NAT → Internet
         (bypasses FortiGate entirely)

EXPECTED traffic path:
Ubuntu → FortiGate port2 → IPS inspection → WAN → Internet
```

**Why this matters in production:**

This exact scenario occurs in enterprise environments
when:

```
1. Servers have multiple network interfaces —
   one through the firewall, one directly on 
   a switch with internet access

2. Hypervisor virtual switches have NAT enabled 
   independently of the security perimeter

3. Legacy network segments are added to existing
   infrastructure without updating firewall policy

4. Shadow IT devices connect directly to ISP-
   provided routers bypassing the corporate firewall

5. Cloud workloads have direct internet gateways
   configured in addition to firewall routes
```

In every case the firewall shows healthy status.
No alerts fire. No one knows traffic is bypassing
the security perimeter.

**The correct architectural fix:**

A dedicated VMnet2 with no host adapter and no
DHCP service, assigned exclusively to FortiGate
port2 and Ubuntu — removing all alternative
routing paths and forcing 100% of Ubuntu's
traffic through the firewall.

This is the same principle applied in enterprise
environments: eliminate alternative routing paths,
enforce traffic through the security perimeter,
and verify with packet capture rather than
assuming the firewall is working.

**Detection methodology used:**

```bash
# Step 1 — Generate test traffic
curl http://testmyids.com   # From Ubuntu

# Step 2 — Check if IPS detected it
execute log filter category 4
execute log display
# Result: No new entries — suspicious

# Step 3 — Verify packets at interface level
diagnose sniffer packet port2 'host 10.10.10.128' 4
# Result: ZERO packets — bypass confirmed

# Step 4 — Check routing table
get router info routing-table all
# Revealed alternative path through VMware NAT
```

This diagnostic sequence — suspect the detection
gap, verify at the packet level, confirm the
routing bypass — is the same methodology used
by enterprise network security engineers to
investigate suspected firewall bypass attacks.

---

## Technical Implementation

---

### Part 1 — FortiGate VM Setup & Deployment

**Platform:** FortiGate VM v7.6.6 (VMware ESXi OVF)
**RAM:** 2GB | **vCPUs:** 2 | **Interfaces:** port1 (WAN), port2 (LAN)

**Licence activation:**
FortiGate VM requires a licence to access the GUI
and full features. Activated free evaluation licence
via FortiCare (support.fortinet.com). All lab
configurations completed within the 3-policy and
3-interface evaluation limits.

**Interface configuration:**
```bash
config system interface
    edit port1
        set mode dhcp
        set allowaccess ping https ssh http
    next
    edit port2
        set mode static
        set ip 10.10.10.1 255.255.255.0
        set allowaccess ping https ssh http
    next
end

# Verification
diagnose ip address list
# IP=192.168.116.152 devname=port1
# IP=10.10.10.1      devname=port2
```

**Hurdle encountered — IP conflict on VMnet1:**

VMware's VMnet1 host adapter was using
192.168.199.1 — the same IP initially assigned
to FortiGate port2. The host machine was
intercepting all traffic before it reached
FortiGate.

Resolution: Changed VMnet1 subnet from
192.168.199.0 to 10.10.10.0 in VMware Virtual
Network Editor, then reconfigured port2 to
10.10.10.1 on the new subnet.

---

### Part 2 — Security Zones & Firewall Policies

**Zone creation:**
```bash
config system zone
    edit 'WAN'
        set interface port1
    next
    edit 'LAN'
        set interface port2
    next
end
```

**FortiOS zone syntax discovery:**

After assigning interfaces to zones, FortiGate
requires zone names in firewall policies — not
interface names. Using port1/port2 directly
returns `node_check_object fail! Return code -651`.

This is a FortiOS-specific behaviour that catches
experienced network engineers who switch from
interface-based to zone-based policy models.

**Firewall policies:**

```bash
# Policy 1 — LAN to Internet with NAT
config firewall policy
    edit 1
        set name 'LAN to Internet'
        set srcintf 'LAN'
        set dstintf 'WAN'
        set srcaddr 'all'
        set dstaddr 'all'
        set action accept
        set schedule 'always'
        set service 'ALL'
        set nat enable
    next
end

# Policy 2 — GeoBlocking: Deny all WAN to LAN
config firewall policy
    edit 2
        set name 'GeoBlocking'
        set srcintf 'WAN'
        set dstintf 'LAN'
        set srcaddr 'all'
        set dstaddr 'all'
        set action deny
        set schedule 'always'
        set service 'ALL'
    next
end

# Policy 3 — SSL VPN to LAN
config firewall policy
    edit 3
        set name 'SSL VPN to LAN'
        set srcintf 'ssl.root'
        set dstintf 'LAN'
        set action accept
        set srcaddr 'all'
        set dstaddr 'all'
        set schedule 'always'
        set service 'ALL'
    next
end
```

**Final policy table:**

| # | Name | Source | Destination | Action | NAT |
|---|---|---|---|---|---|
| 1 | LAN to Internet | LAN / all | WAN / all | ACCEPT | ✓ |
| 2 | GeoBlocking | WAN / all | LAN / all | DENY | ✗ |
| 3 | SSL VPN to LAN | ssl.root / all | LAN / all | ACCEPT | ✗ |
| 0 | Implicit Deny | all | all | DENY | ✗ |

---

### Part 3 — IPS & Deep Packet Inspection

**FortiOS 7.6 UTM syntax discovery:**

The lab manual used FortiOS 6.x syntax which
fails on 7.6 with `command parse error Return code -61`.

FortiOS 7.6 requires `utm-status enable` before
IPS sensor and SSL profile commands can be applied.
This is a version migration issue that affects
any organization upgrading from FortiOS 6.x to 7.x.

```bash
# FortiOS 7.6 correct syntax
config firewall policy
    edit 1
        set utm-status enable
        set ssl-ssh-profile 'certificate-inspection'
        set ips-sensor 'corporate_sensor'
    next
end
```

**IPS sensor configuration:**

```bash
config ips sensor
    edit 'corporate_sensor'
        set comment 'Corporate IPS policies'
        config entries
            edit 1
                set action block
                set log enable
                set status enable
            next
        end
    next
end
```

**IPS detections recorded:**

```
Log 1: type=utm subtype=ips eventtype=botnet
       msg='Botnet C&C Communication'
       severity=high action=detected

Log 2: type=utm subtype=ips eventtype=signature
       attack='test_attack'
       severity=high action=detected
```

The IPS engine detected actual botnet command
and control communication patterns — real threat
data from a production-grade security appliance.

---

### Part 4 — SSL VPN Configuration

All SSL VPN configuration was completed in CLI.
The FortiGate evaluation licence prevents the
SSL VPN daemon (sslvpnd) from starting — a
vendor-imposed restriction, not a configuration error.

**Configuration completed:**
```bash
# VPN user and group
config user local
    edit 'vpnuser1'
        set type password
        set passwd 'SecurePass2024!'
    next
end

config user group
    edit 'sslvpn-group'
        set member 'vpnuser1'
    next
end

# SSL VPN settings
config vpn ssl settings
    set servercert 'Fortinet_Factory'
    set port 443
    set status enable
    set source-interface 'WAN'
    set source-address 'all'
    set default-portal 'web-access'
end
```

**Diagnosis of daemon failure:**

```bash
diagnose sys top
# sslvpnd NOT in process list

diagnose sys tcpsock
# Port 443 NOT listed as listening

diagnose test application sslvpn 1
# Command fail Return code -61 (licence restriction)
```

**In a production environment with valid licence:**
```bash
sudo openconnect --protocol=fortinet \
  192.168.116.152:443
# Username: vpnuser1
# Expected: VPN tunnel established,
#           IP assigned from SSLVPN_TUNNEL_ADDR1 pool
```

---

### Part 5 — Firewall Hardening

```bash
# 1. Change admin port to reduce attack surface
config system global
    set admin-sport 8443
    set admin-https-redirect enable
end

# 2. Restrict admin access to trusted subnets only
config system admin
    edit 'admin'
        set trusthost1 192.168.116.0 255.255.255.0
        set trusthost2 10.10.10.0 255.255.255.0
    next
end

# 3. Remote syslog — forward logs to SIEM
config log syslogd setting
    set status enable
    set server '192.168.116.148'
    set port 514
end

# 4. Tighten session timers
config system global
    set tcp-halfclose-timer 10
    set tcp-halfopen-timer 5
    set udp-idle-timer 30
end
```

**Verification:**
```bash
show system admin admin | grep trusthost
# set trusthost1 192.168.116.0 255.255.255.0
# set trusthost2 10.10.10.0 255.255.255.0

show log syslogd setting
# set status enable
# set server 192.168.116.148
```

---

## All Hurdles Documented

| # | Issue | Root Cause | Resolution |
|---|---|---|---|
| 1 | Downloaded AliCloud image instead of VMware | Wrong platform in download portal | Re-selected VMware ESXi platform |
| 2 | GUI inaccessible without licence | FortiGate VM requires licence | Activated free evaluation via FortiCare |
| 3 | IP conflict — VMnet1 at same IP as port2 | VMware auto-assigns host adapter IPs | Changed VMnet1 subnet to 10.10.10.0 |
| 4 | Policy commands failed with port1/port2 | Zone-assigned interfaces need zone names | Used WAN/LAN zone names in policies |
| 5 | Policy creation failed — missing service | FortiOS requires explicit service field | Added set service ALL to all policies |
| 6 | Port 443 conflict — GUI and SSL VPN | Both services on same port | Moved GUI to port 8443 |
| 7 | SSL VPN daemon not starting | Evaluation licence blocks sslvpnd | Cannot resolve — requires paid licence |
| 8 | IPS commands failed — syntax error | FortiOS 7.6 requires utm-status enable first | Used modern UTM syntax |
| 9 | Ubuntu traffic bypassing FortiGate | VMware virtual switch internal NAT | Disabled VMnet1 DHCP/host adapter — partial fix |

---

## Completion Status

| Objective | Status | Notes |
|---|---|---|
| FortiGate VM deployed | ✅ Complete | v7.6.6 VMware ESXi |
| Evaluation licence activated | ✅ Complete | FortiCare free trial |
| Interface configuration | ✅ Complete | port1 WAN, port2 LAN |
| Security zones created | ✅ Complete | WAN and LAN zones |
| Firewall policies | ✅ Complete | 3 policies within eval limit |
| GeoBlocking policy | ✅ Complete | Deny all WAN to LAN |
| SSL VPN configured in CLI | ⚠️ Partial | Config done, daemon blocked by licence |
| SSL VPN client connection | ✗ Blocked | Evaluation licence restriction |
| SSL/SSH inspection profile | ✅ Complete | certificate-inspection applied |
| IPS sensor created | ✅ Complete | corporate_sensor |
| IPS detections recorded | ✅ Complete | Botnet C&C detected |
| Admin port hardened | ✅ Complete | Port 8443 |
| Admin access restricted | ✅ Complete | Two trusted subnets |
| Remote syslog configured | ✅ Complete | Forwarding to Kali:514 |
| Session timers tightened | ✅ Complete | TCP/UDP timers set |
| Firewall bypass discovered | ✅ Documented | VMware virtual switch bypass |

---

## Defensive Framework Mapping

| Control Implemented | NIST 800-53 | CIS Control | Defensive Action |
|---|---|---|---|
| Zone-based firewall policies | SC-7 | CIS 12 | Network boundary protection |
| GeoBlocking — deny WAN to LAN | SC-7(5) | CIS 12.2 | Inbound traffic filtering |
| IPS sensor with UTM | SI-3 | CIS 10 | Malicious code protection |
| Botnet C&C detection | SI-3, IR-4 | CIS 13 | Threat detection |
| Admin port changed (8443) | CM-7 | CIS 4.2 | Reduce attack surface |
| Admin access restricted to subnets | AC-17 | CIS 4.3 | Access control |
| Remote syslog to SIEM | AU-9 | CIS 8.2 | Audit log protection |
| Session timer hardening | SC-10 | CIS 12.6 | Resource exhaustion prevention |

---

## What I Would Do Differently

**1. Dedicated VMnet for FortiGate LAN**

Create VMnet2 with no host adapter and no DHCP
service. Assign FortiGate port2 and Ubuntu
exclusively to VMnet2. This eliminates the
alternative routing path and forces 100% of
Ubuntu's traffic through the firewall — enabling
full IPS validation.

This is the correct architecture for any lab
or production environment where you need to
verify that traffic is actually traversing
the security perimeter.

**2. Paid licence for SSL VPN testing**

The evaluation licence blocks SSL VPN daemon
startup entirely. A university-provided evaluation
key or a paid licence would enable full tunnel
mode testing — allowing complete validation of
the remote access security architecture.

**3. FortiGate Cloud or FortiOS VM with full licence**

FortiGate offers a cloud-based trial through
FortiCloud that provides a fully licenced
evaluation environment. This would remove all
the evaluation restrictions encountered and
enable testing of the complete feature set.

---

## The Bigger Lesson

The most valuable outcome of this engagement was
not the successful configurations. It was the
discovery that a correctly configured, properly
licenced enterprise firewall can be completely
ineffective due to a routing architecture flaw
that generates zero alerts.

This changes how I think about firewall validation.
The question is not just:

> *"Is the firewall configured correctly?"*

It is:

> *"Is traffic actually traversing the firewall?"*

These are different questions. The first is
answered by reviewing policy configuration.
The second requires active verification using
packet capture at the interface level — the
same methodology used to discover the bypass
in this engagement.

In a production security audit, validating
traffic paths with interface-level packet
capture is now a mandatory step in my
methodology — not an optional check.

---

## How This Connects to My Other Work

The IPS detection capabilities demonstrated here
directly complement the host-based detection in my
[SOC Automation Lab](https://github.com/Deloney-code/soc-automation-lab)
where Wazuh provides endpoint visibility.
Together they form a complete detection architecture:

```
Host-based detection:    Wazuh SIEM (SOC lab)
Network-based detection: Suricata IDS (parallel lab)
Perimeter detection:     FortiGate IPS (this lab)
```

The remote syslog configuration sending FortiGate
logs to a central collector mirrors the log
aggregation architecture in my
[Enterprise Linux IAM Hardening lab](https://github.com/Deloney-code/enterprise-linux-iam-hardening)
where centralized logging was identified as
critical for detecting log-clearing attacks.

The zone-based access control model maps directly
to the IAM principles in my
[MedData Hospital Compliance Lab](https://github.com/Deloney-code/meddata-iam-compliance-lab) —
network zones enforcing the same least-privilege
boundaries that PAM and Linux ACLs enforce at
the host level.

---

## Screenshots Required

```
□ FortiGate GUI dashboard — showing healthy status
□ Network adapter config in VMware settings
□ Security zones in GUI (Policy & Objects)
□ Firewall policy table — all 3 policies visible
□ IPS sensor configuration
□ IPS log showing botnet C&C detection
□ Packet sniffer showing zero packets (bypass evidence)
□ Syslog configuration verified
□ Admin trusthost configuration verified
□ FortiGate GUI on port 8443 — hardened access
```

---

## Tools & Platform

| Tool | Version | Purpose |
|---|---|---|
| FortiGate VM | v7.6.6 | Enterprise NGFW |
| VMware Workstation | — | Hypervisor |
| Kali Linux | — | Attacker / WAN side |
| Ubuntu Server | — | Protected server / LAN side |
| FortiOS CLI | 7.6 | Configuration and diagnostics |
| FortiGate GUI | — | Policy management and monitoring |

---

## About

**Sime Delonney Njeba**
CEH v13 — Grade A | M.Sc. Cybersecurity (In Progress)
University of Bamenda — Centre for Cybersecurity & Mathematical Cryptology

[GitHub](https://github.com/Deloney-code) ·
[LinkedIn](https://linkedin.com/in/sime-delonney-njeba-10b89a33a)

---

> All testing conducted in a fully isolated VMware
> Workstation environment. No production systems
> or real networks were accessed or affected.
> FortiGate evaluation licence used in accordance
> with Fortinet's terms of service.
