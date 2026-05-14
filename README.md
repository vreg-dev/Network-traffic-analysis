# Network-traffic-analysis
Network packet analysis and anomaly detection using Wireshark
# 📡 Network Traffic Analysis

**Tool Used:** Wireshark  
**Author:** Gervasious Maingi (vreg-dev)  
**Focus:** Packet capture, protocol analysis, anomaly detection

---

## 🎯 Objective

Capture and analyse live network traffic to identify 
normal vs suspicious behaviour using Wireshark.

---

## 🔍 What Was Analysed

| Protocol | Finding |
|----------|---------|
| TCP | 3-way handshake verification |
| ARP | Checked for ARP spoofing attempts |
| DNS | Monitored for unusual DNS queries |
| ICMP | Detected ping sweeps |
| HTTP | Identified unencrypted traffic |

---

## 🚨 Anomalies Identified

- **Port Scan Detected** — Multiple SYN packets 
  from single source to multiple ports
- **ARP Spoofing Attempt** — Duplicate IP-MAC 
  mappings found in ARP table
- **Unencrypted Credentials** — HTTP login 
  captured in plaintext

---

## 🛡️ Recommendations

1. Enable HTTPS across all web services
2. Implement Dynamic ARP Inspection (DAI)
3. Use IDS/IPS to detect port scan patterns
4. Segment network using VLANs

---

## 🔧 Tools & Commands

```bash
# Capture traffic on interface
wireshark -i eth0

# Filter by protocol
tcp.flags.syn == 1
arp.duplicate-address-detected
http.request.method == "POST"
```

---

