# Azure Secure Cloud Infrastructure Lab — Test Evidence

**Author:** Jackson Harmon  
**Test session:** December 21–22, 2026 (UTC)

This file records excerpts of terminal output shared during the lab session, the reported external access test results, and observations from Azure Monitor screenshots. IP addresses are redacted. It is not a set of newly captured screenshots or a live assessment. The commands below were executed in the lab environment; only relevant output is included.

## 1. VM and initial service verification

Commands:

```bash
hostname
uptime
sudo ufw status
systemctl is-active nginx
```

Recorded output excerpts:

```text
vm-web-lab
00:00:51 up 6 min, 1 user, load average: 0.07, 0.15, 0.09
Status: active
OpenSSH       ALLOW       Anywhere
OpenSSH (v6)  ALLOW       Anywhere (v6)
inactive
```

UFW was active before the Nginx service was started.

## 2. Local HTTP validation

Commands:

```bash
systemctl is-active nginx
curl -I http://localhost
```

Recorded output excerpts:

```text
active
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Tue, 22 Dec 2026 00:05:23 GMT
Content-Type: text/html
Content-Length: 615
```

**Result:** Nginx was running and responded successfully to a local request.

## 3. Source-IP filtering

UFW HTTP access was limited to the approved public IP. The following are recorded excerpts of the numbered firewall status, with the source address redacted:

```text
Status: active

[ 1] OpenSSH       ALLOW IN    Anywhere
[ 2] 80/tcp        ALLOW IN    [APPROVED CLIENT IP]
[ 3] OpenSSH (v6)  ALLOW IN    Anywhere (v6)
```

The Azure NSG had TCP 22 and TCP 80 rules at priorities 100 and 110, respectively. The HTTP rule was narrowed to the approved client address for the external access test.

| Reported test | Result |
|---|---|
| Open the web page on the approved Mac network | Webpage loaded |
| Open the web page on a separate phone cellular network | Access failed as intended |

These tests validate the combined source-IP restrictions on the tested paths, not an isolated test of each filtering layer.

## 4. Nginx access and error log review

Commands:

```bash
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

Relevant recorded access-log fields (client and server address redacted; user agent omitted):

```text
::1 - - [22/Dec/2026:00:05:23 +0000] "HEAD / HTTP/1.1" 200 0
[APPROVED CLIENT IP] - - [22/Dec/2026:00:38:22 +0000] "GET / HTTP/1.1" 200 409
[APPROVED CLIENT IP] - - [22/Dec/2026:00:38:22 +0000] "GET /favicon.ico HTTP/1.1" 404 196
```

Recorded error-log entry:

```text
2026/12/22 00:04:35 [notice] 2004#2004: using inherited sockets from "5;6;"
```

**Result:** A successful request to the main page appeared in the logs. The separate favicon 404 did not indicate failure of the main page.

## 5. Azure Monitor observations

The following displayed aggregate values were transcribed from the four Azure Monitor screenshots shared during the lab. They describe the selected chart window, not benchmarks or ongoing measurements.

| Metric | Aggregation | Shown value |
|---|---|---:|
| Percentage CPU | Average | 0.4600% |
| CPU Credits Remaining | Average | 76.56 |
| Network In Total | Sum | 12.8 MiB |
| Network Out Total | Sum | 7.6 MiB |

The charts showed transient CPU and network activity and an increase in remaining CPU credits. No automated alerting integration was tested.

## 6. Simulated service outage and recovery

Commands:

```bash
sudo systemctl stop nginx
systemctl is-active nginx
curl -I http://localhost
```

Recorded output excerpt:

```text
inactive
curl: (7) Failed to connect to localhost port 80 after 0 ms: Couldn't connect to server
```

Recovery commands:

```bash
sudo systemctl start nginx
systemctl is-active nginx
curl -I http://localhost
```

Recorded output excerpt:

```text
active
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Tue, 22 Dec 2026 02:27:37 GMT
Content-Type: text/html
Content-Length: 488
```

**Result:** The intentional service failure was reproduced locally and service availability was restored and verified.

## 7. Cost management

After completing the lab, I confirmed that the Azure VM was stopped (deallocated) on December 23, 2026. This is a user-reported status, not an independently retrieved Azure snapshot.

## Evidence limitations

This document is a record of observed and user-reported results. It does not include original screenshot files. It demonstrates the specific configuration and service tests performed, rather than claiming that the environment was comprehensively audited or production-ready.
