# Cyber Wolf IoT Python Code (Lab Only)

Notes developed by: Tamilselvan  
Use these scripts **only** in an authorized lab environment.

Each snippet is standalone and uses the Python standard library only.
Save the code to a file and run with `python3 <file>.py`.

---

## 1) TCP Port Check (Small List)
Use a short, approved list of ports to avoid noisy scans.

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

---

## 2) Banner Grab (Safe for Known Services)
Useful for SSH or HTTP services that send an initial banner.

```
#!/usr/bin/env python3
import socket
import sys

HOST = sys.argv[1] if len(sys.argv) > 1 else "192.168.50.20"
PORT = int(sys.argv[2]) if len(sys.argv) > 2 else 22

with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
    sock.settimeout(2.0)
    sock.connect((HOST, PORT))
    banner = sock.recv(1024)
    print(banner.decode(errors="replace").strip())
```

---

## 3) HTTP Header Snapshot
Quickly view HTTP status and headers.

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

---

## 4) HTTP GET (Preview Body)
Fetch a small snippet of the response body for inspection.

```
#!/usr/bin/env python3
import sys
import urllib.request

url = sys.argv[1] if len(sys.argv) > 1 else "http://192.168.50.20"
with urllib.request.urlopen(url, timeout=5) as resp:
    print(f"Status: {resp.status}")
    body = resp.read(2048)
    print(body.decode(errors="replace"))
```

---

## 5) TLS Certificate Details
Inspect certificate fields on HTTPS endpoints.

```
#!/usr/bin/env python3
import socket
import ssl
import sys

HOST = sys.argv[1] if len(sys.argv) > 1 else "192.168.50.20"
PORT = int(sys.argv[2]) if len(sys.argv) > 2 else 443

context = ssl.create_default_context()
with socket.create_connection((HOST, PORT), timeout=5) as sock:
    with context.wrap_socket(sock, server_hostname=HOST) as ssock:
        cert = ssock.getpeercert()
        print("Subject:", cert.get("subject"))
        print("Issuer:", cert.get("issuer"))
        print("Not Before:", cert.get("notBefore"))
        print("Not After:", cert.get("notAfter"))
```

---

## 6) Firmware Hash (Evidence)
Capture a cryptographic hash for reporting.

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

---

## 7) Local Config Review (Simple)
Scan a local config file for common weak patterns.

```
#!/usr/bin/env python3
import re
import sys

path = sys.argv[1] if len(sys.argv) > 1 else "config.txt"
patterns = [
    r"password\s*=\s*(.+)",
    r"token\s*=\s*(.+)",
    r"secret\s*=\s*(.+)",
]

with open(path, "r", encoding="utf-8", errors="ignore") as f:
    content = f.read()

for pattern in patterns:
    for match in re.findall(pattern, content, flags=re.IGNORECASE):
        print(f"Potential secret: {match}")
```

---

### Reminder
Only run these scripts against devices and services that are explicitly
authorized in your lab scope.
