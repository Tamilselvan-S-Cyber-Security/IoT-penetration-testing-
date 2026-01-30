# Cyber Wolf: IoT Penetration Testing Guide (Basic to Intermediate)

Title: Cyber Wolf - Creating for IoT Penetration Testing  
Notes developed by: Tamilselvan

This guide is for authorized security testing only.
Always obtain written permission, define scope, and follow local laws.

## Table of Contents
1. Purpose and Ethics
2. IoT Threat Model Basics
3. Engagement Workflow (Basic to Intermediate)
4. Lab Setup (Safe Test Environment)
5. Tooling (Reasoned, Minimal Set)
6. Using Tools (Lab Examples)
7. Python Lab Scripts (Safe Examples)
8. Basic Test Checklist
9. Intermediate Test Checklist
10. Wireless and Radio Considerations
11. Cloud and Mobile App Considerations
12. Common Findings and Evidence Tips
13. Reporting Template (Concise)
14. Detailed Example (Lab Scenario)
15. Remediation Notes

---

## 1) Purpose and Ethics
- Authorized scope only. Do not test real-world devices or networks
  without explicit permission.
- Safety first. IoT devices often control physical systems. Avoid
  tests that could cause damage or outages.
- Data handling. Do not collect personal data unless required for
  evidence. Minimize retention.
- Stop when impact is proven. Demonstrate risk with minimal impact,
  then document and report.

---

## 2) IoT Threat Model Basics
IoT systems typically include:
- Device firmware (embedded OS, update mechanism, storage)
- Network services (HTTP, MQTT, UPnP, Telnet/SSH, custom protocols)
- Cloud backend (APIs, device management, telemetry)
- Mobile and web apps (authentication, device pairing)
- Hardware interfaces (UART, JTAG, debug ports)
- Wireless protocols (Wi-Fi, Bluetooth, Zigbee, Z-Wave, LoRa)

Attack surface is broader than a single IP address. Testing should
include all components that interact with the device.

---

## 3) Engagement Workflow (Basic to Intermediate)
1. Scoping and rules of engagement
   - Device models, firmware versions, environments, allowed techniques
2. Recon and asset inventory
   - Identify device IPs, cloud endpoints, mobile app features
3. Enumeration
   - Services, ports, protocols, web and admin portals
4. Vulnerability testing
   - Authentication, transport security, firmware integrity
5. Validation and evidence
   - Confirm impact with minimal disruption
6. Reporting and remediation
   - Clear findings, risk, and fixes

---

## 4) Lab Setup (Safe Test Environment)
Use an isolated lab network:
- Dedicated router or VLAN for IoT testing
- No production data
- Snapshot or backup device configs
- Ability to factory reset devices
- Packet capture on the lab network

Recommended lab components:
- Test router (or VLAN in a managed switch)
- Laptop with Linux tools
- Optional: USB-TTL adapter for serial console

---

## 5) Tooling (Reasoned, Minimal Set)
Basic:
- nmap - discovery and service identification
- curl - API probing and HTTP checks
- Browser dev tools - web UI inspection
- tcpdump or Wireshark - traffic inspection

Intermediate:
- binwalk - firmware extraction
- strings, file - static analysis
- ghidra (or similar) - reverse engineering
- mosquitto_pub/sub - MQTT testing (when applicable)

Keep tooling minimal and justified by scope.

---

## 6) Using Tools (Lab Examples)
All commands assume an authorized lab environment. Replace IPs with
your test device.

nmap (light service check):
```
nmap -sV -p 22,80,443,1883,5683 192.168.50.20
```

curl (headers and login page):
```
curl -I http://192.168.50.20
curl -v http://192.168.50.20/login
```

tcpdump (capture device traffic):
```
sudo tcpdump -i wlan0 host 192.168.50.20 -w iot_lab.pcap
```

mosquitto_sub (MQTT with credentials):
```
mosquitto_sub -h 192.168.50.20 -t "device/#" -u testuser -P testpass -v
```

binwalk (firmware extraction):
```
binwalk -e firmware.bin
```

strings (quick secrets review):
```
strings -n 8 firmware.bin | less
```

Only use these tools against lab devices within your approved scope.

---

## 7) Python Lab Scripts (Safe Examples)
These examples use only the Python standard library. Save the script to
a file and run with python3.

### A) Quick port check (small list)
```
#!/usr/bin/env python3
import socket
import sys

HOST = sys.argv[1] if len(sys.argv) > 1 else "192.168.50.20"
PORTS = [22, 80, 443, 1883, 5683]

def is_open(host, port, timeout=1.0):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
        sock.settimeout(timeout)
        return sock.connect_ex((host, port)) == 0

for port in PORTS:
    status = "open" if is_open(HOST, port) else "closed"
    print(f"{HOST}:{port} {status}")
```

### B) HTTP header snapshot
```
#!/usr/bin/env python3
import sys
import urllib.request

url = sys.argv[1] if len(sys.argv) > 1 else "http://192.168.50.20"
req = urllib.request.Request(url, method="HEAD")
with urllib.request.urlopen(req, timeout=5) as resp:
    print(f"Status: {resp.status}")
    for k, v in resp.headers.items():
        print(f"{k}: {v}")
```

### C) Firmware hash (evidence)
```
#!/usr/bin/env python3
import hashlib
import sys

path = sys.argv[1] if len(sys.argv) > 1 else "firmware.bin"
sha256 = hashlib.sha256()
with open(path, "rb") as f:
    for chunk in iter(lambda: f.read(8192), b""):
        sha256.update(chunk)
print(f"{path}  {sha256.hexdigest()}")
```

Only use these scripts in an authorized lab environment.

---

## 8) Basic Test Checklist
Network Discovery
- Identify device IPs on the lab network
- Confirm reachable services and ports

Service Enumeration
- HTTP/HTTPS admin portals
- MQTT, CoAP, Telnet/SSH, UPnP

Authentication Checks
- Default credentials (from vendor docs)
- Enforce password changes on first boot
- Brute force is out of scope unless explicitly approved

Transport Security
- HTTPS enabled and valid certificate?
- Sensitive data sent in cleartext?

Basic Web Security
- Session handling (cookies, timeouts)
- Authorization checks per user role

---

## 9) Intermediate Test Checklist
Firmware Analysis
- Extract firmware from vendor image
- Look for hardcoded secrets, debug flags, keys
- Identify outdated libraries and CVEs

Update Mechanism
- Verify update authenticity (signatures or checksums)
- Ensure updates are fetched over TLS
- Confirm rollback and integrity controls

API and Cloud
- Enumerate endpoints used by device or mobile app
- Check token lifetimes and scopes
- Verify device to cloud identity binding

Hardware Interfaces
- Check for exposed UART/JTAG
- Verify debug interfaces are disabled in production

---

## 10) Wireless and Radio Considerations
Only test in a controlled lab:
- Wi-Fi: ensure strong WPA2/WPA3 configuration
- Bluetooth/Zigbee: pair with test devices only
- Avoid sniffing or testing outside your lab

---

## 11) Cloud and Mobile App Considerations
- Inspect mobile app traffic using a test proxy
- Verify TLS and certificate validation
- Ensure API endpoints reject unauthorized access
- Check device pairing flows for abuse

---

## 12) Common Findings and Evidence Tips
Common issues:
- Default or weak credentials
- Insecure update channels
- Hardcoded secrets in firmware
- Debug services exposed (Telnet/UART)
- Missing TLS or broken certificate validation

Evidence tips:
- Capture screenshots of admin pages
- Save packet captures for proof
- Record firmware hashes
- Document exact steps and timestamps

---

## 13) Reporting Template (Concise)
Finding:  
Risk: (Low/Medium/High)  
Affected Component:  
Impact:  
Evidence:  
Reproduction Steps (Authorized Lab):  
Recommendation:  

---

## 14) Detailed Example (Lab Scenario)
Scenario: Testing a smart plug in a lab network.  
Scope: Single device, firmware v1.2, local admin UI only.

### Step 1: Identify Device IP
Use the lab router or DHCP table to find the device IP.

### Step 2: Enumerate Services
Run a light scan for common ports:
```
nmap -sV -p 22,80,443,1883,5683 192.168.50.20
```
Example result (lab-only):
- 80/tcp: HTTP admin UI
- 1883/tcp: MQTT broker

### Step 3: Admin UI Checks
- Open http://192.168.50.20 in a browser
- Verify if a password is required on first boot
- Check if the UI forces a password change
- Confirm session timeout and logout behavior

### Step 4: Basic HTTP Security
Check headers using curl:
```
curl -I http://192.168.50.20
```
Look for missing security headers or cleartext login forms.

### Step 5: MQTT Access Check (Authorized Only)
If MQTT is in scope, verify authentication is required:
```
mosquitto_sub -h 192.168.50.20 -t "#" -v
```
If you receive data without credentials, document it as a finding.

### Step 6: Firmware Review (Intermediate)
If vendor firmware is available:
- Extract with binwalk
- Search for hardcoded keys or default passwords
- Validate that update checksums or signatures exist

### Step 7: Document and Report
- Summarize the attack surface
- Record evidence and exact test steps
- Provide remediation guidance

Example finding:
"MQTT broker allowed unauthenticated subscriptions, exposing device state."

---

## 15) Remediation Notes
- Enforce strong passwords at first boot
- Disable unused services by default
- Require authentication for MQTT/CoAP
- Sign firmware updates and verify integrity
- Remove debug interfaces from production builds

---

Final note:
This guide is designed for basic to intermediate IoT penetration
testing in a controlled lab environment.
Notes developed by Tamilselvan for the Cyber Wolf series.
