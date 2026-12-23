# Azure Secure Cloud Infrastructure Lab

**Author:** Jackson Harmon  
**Project period:** December 2026  
**Scope:** Personal, hands-on cloud security and systems engineering lab

## Overview

I deployed and secured a Linux web server on Microsoft Azure, implementing network- and host-level access controls, SSH hardening, service validation, log analysis, and infrastructure monitoring. I tested access from an approved network and a separate unapproved network, then simulated and recovered from an Nginx service outage.

The objective was not simply to host a webpage, but to practice the operational responsibilities of a cloud or infrastructure security engineer: provision resources, restrict access, verify controls, identify service failures, and restore availability.

## Architecture

```mermaid
flowchart TD
    A["Authorized client: approved public IP /32"] -->|"TCP 22: SSH; TCP 80: HTTP"| P["Azure public IP"]
    B["Unapproved network"] -->|"HTTP access attempted"| X["Denied by source-IP filtering"]
    P --> S["Subnet-level NSG: nsg-web-lab"]
    S --> N["NIC-level NSG: nsg-web-lab"]
    N --> F["Ubuntu UFW host firewall"]
    F -->|"TCP 22"| H["OpenSSH: key authentication"]
    F -->|"TCP 80"| W["Nginx web server"]
    W --> L["Nginx access and error logs"]
    M["Azure Monitor: VM host metrics"] -.-> V["vm-web-lab"]
    subgraph AZ["Azure virtual network: vnet-cloud-lab"]
        S
        N
        subgraph V["Ubuntu virtual machine"]
            F
            H
            W
            L
        end
    end
```

The diagram represents the tested lab configuration, not a production reference architecture. Azure network security groups (NSGs) filter traffic before it reaches Ubuntu's host firewall. Nginx then serves authorized HTTP requests. Azure Monitor and Linux application logs provide complementary visibility. Actual public and private IP addresses are intentionally omitted.

## Environment

| Component | Configuration |
|---|---|
| Subscription | Azure for Students |
| Resource group | `rg-cloud-engineering-lab` |
| Virtual network | `vnet-cloud-lab` |
| Subnet | Lab subnet inside the virtual network |
| Network security group | `nsg-web-lab` |
| Virtual machine | `vm-web-lab` |
| VM region | Spain Central |
| VM size | `Standard_B2ts_v2` |
| Operating system | Ubuntu Server 24.04 LTS |
| Remote access | OpenSSH with SSH-key authentication |
| Host firewall | Uncomplicated Firewall (UFW) |
| Web service | Nginx 1.24.0 (Ubuntu) |
| Monitoring | Azure Monitor and Linux/Nginx logs |

## Implementation

### 1. Provision cloud infrastructure

- Created a dedicated resource group and virtual network with a subnet.
- Configured an NSG and associated it with the lab subnet and VM network interface.
- Provisioned an Ubuntu virtual machine with a public IP and key-based SSH access.
- Connected remotely and verified the hostname, uptime, and package maintenance.

### 2. Apply defense-in-depth controls

Configured the Azure NSG and Linux UFW separately, so traffic had to satisfy both layers of inbound filtering before reaching the web service.

| Layer | Service | Port/protocol | Tested configuration |
|---|---|---|---|
| Azure NSG | SSH | TCP 22 | Allowed from approved public IP only (`/32`); priority 100 |
| Azure NSG | HTTP | TCP 80 | Allowed from approved public IP only (`/32`); priority 110 |
| Ubuntu UFW | SSH | TCP 22 | OpenSSH profile allowed; source restriction enforced by the Azure NSG |
| Ubuntu UFW | HTTP | TCP 80 | Allowed from the approved public IP |
| Ubuntu UFW | Unmatched inbound | — | Default deny |
| Ubuntu UFW | Outbound | — | Default allow |

The HTTP NSG rule was initially named `Allow-HTTP-Internet`, then narrowed to the approved source address for testing. Azure's built-in NSG rules were retained. The UFW OpenSSH profile did not independently restrict SSH by source IP; the Azure NSG provided that restriction for the tested external path.

SSH was configured to use key authentication with password login disabled, and root password authentication restricted. I verified remote access after the configuration work. This does not claim that all direct root logins were disabled or that every possible inbound path was tested.

### 3. Deploy and validate the web service

Installed Nginx, hosted a small custom lab landing page, and validated the service locally and remotely. The page identified the project and summarized its VM, NSG, UFW, source-IP filtering, and SSH authentication controls.

```bash
hostname
uptime
sudo ufw status numbered
systemctl is-active nginx
curl -I http://localhost
```

Local service verification returned `active` and HTTP `200 OK`.

### 4. Test network access restrictions

- Accessed the webpage from my approved laptop network; the request succeeded.
- Attempted to access the same webpage from a phone using a separate cellular network; the request failed as expected.
- Reviewed the Nginx access log and confirmed the approved client's successful request.

This demonstrated source-IP restriction on the tested external paths. Because the NSG and UFW were both configured to restrict HTTP, the blocked test verifies their combined behavior rather than isolating which layer dropped the connection.

### 5. Monitor the infrastructure and review logs

Viewed the following Azure Monitor host metrics for `vm-web-lab`:

| Metric | Aggregation | Observation |
|---|---|---|
| Percentage CPU | Average | Brief peak followed by low utilization |
| CPU Credits Remaining | Average | Credits increased during low CPU usage |
| Network In Total | Sum | Inbound traffic spike visible |
| Network Out Total | Sum | Outbound traffic visible |

I also inspected application logs directly:

```bash
sudo tail -n 10 /var/log/nginx/access.log
sudo tail -n 10 /var/log/nginx/error.log
```

The access log contained a successful `HEAD /` (200), an approved client `GET /` (200), and a `GET /favicon.ico` (404). The favicon response indicated a missing optional browser icon, not a failure of the main webpage. Azure host metrics were observed manually; no alert rule, log forwarding, SIEM integration, or automatic recovery is claimed.

### 6. Simulate and recover from a service incident

To simulate an application outage on my lab VM, I intentionally stopped the Nginx service and tested local HTTP connectivity.

```bash
sudo systemctl stop nginx
systemctl is-active nginx
curl -I http://localhost
```

**Observed:** `inactive`; curl failed to connect to localhost on port 80.

I then restored service and validated recovery:

```bash
sudo systemctl start nginx
systemctl is-active nginx
curl -I http://localhost
```

**Observed:** `active`; HTTP `200 OK` from Nginx.

This controlled exercise established the importance of separating application/service availability from network access controls. It also demonstrated a straightforward service recovery and post-recovery validation workflow.

## Test results

| Test | Expected | Observed | Result |
|---|---|---|---|
| SSH session to the VM | Remote access succeeds | Connected as `azureuser` | Pass |
| UFW status | Active | Active | Pass |
| Local Nginx request | HTTP 200 | HTTP 200 | Pass |
| HTTP from approved source | Webpage loads | Loaded | Pass |
| HTTP from separate cellular network | Access fails | Failed | Pass |
| Web request log review | Authorized request recorded | HTTP 200 recorded | Pass |
| Azure Monitor | Host metrics available | CPU, credits and network metrics observed | Pass |
| Simulated service outage | Inactive; local HTTP fails | Inactive; connection refused | Pass |
| Service restoration | Active; HTTP 200 | Active; HTTP 200 | Pass |

These results describe the completed lab tests, not a live assessment of the VM today.

## Troubleshooting runbook

When a webpage stops loading, identify whether the problem is a service failure or a blocked network path.

1. Confirm the VM is running in Azure and that its current public IP is correct.
2. From the existing authorized SSH session, check the service and configuration:

   ```bash
   systemctl is-active nginx
   sudo nginx -t
   curl -I http://localhost
   sudo ss -lntp
   ```

3. If the local request works but the approved external client cannot connect, inspect the effective Azure NSG rules, source public IP, and UFW rules; keep the access restrictions in place.
4. Inspect Nginx access/error logs and recent system service logs:

   ```bash
   sudo tail -n 20 /var/log/nginx/access.log
   sudo tail -n 20 /var/log/nginx/error.log
   sudo journalctl -u nginx -n 30 --no-pager
   ```

5. Resolve the identified issue. If Nginx was intentionally stopped in the exercise, start it and repeat local and authorized-client validation.
6. Record symptoms, evidence, corrective action and verification results. Avoid exposing additional inbound ports just to work around an issue.

## Skills demonstrated

Azure IaaS, virtual networks and subnets, network security groups, Linux administration, SSH, UFW, Nginx, defense in depth, source-IP access control, log analysis, Azure Monitor, HTTP testing, service troubleshooting and controlled incident recovery.

## Evidence and portfolio screenshots

The lab session included Azure Monitor screenshots and terminal/browser test outputs. For a public repository, use redacted copies of the original evidence and optionally link them below after uploading them to a `screenshots/` folder:

- Azure VM overview (resource names and VM status, with subscription and IP information masked)
- NSG inbound rules (mask source and destination IPs)
- UFW status and service validation
- Custom Nginx webpage (redact its address bar)
- Nginx log review (mask client and server IPs)
- Four Azure Monitor metric charts
- Outage and successful recovery terminal output

Do not publish SSH private keys, access tokens, subscription identifiers, unredacted public IP addresses, or other sensitive configuration details. This README does not contain original screenshot files.

## Limitations and future improvements

This was a single-instance learning environment, not a production service. It used HTTP over a restricted path rather than HTTPS and did not implement high availability or automatic failover. The recovery test simulated an intentional service stop, not a genuine security breach.

Possible extensions include TLS, SSH access through a private connection or managed bastion, narrower host-level SSH source restrictions, Azure Monitor alerts, centralized logging, infrastructure as code, and automated health checks. These are proposed improvements, not completed features.

## Cost management and shutdown

When the lab is not being used, stop the VM through the Azure portal and confirm **Stopped (deallocated)**. Deallocation avoids ongoing VM compute charges; retained disks and networking resources may still incur charges. Review the resource group and cost management dashboard before leaving resources deployed. The current VM power state has not been independently verified for this write-up.

## References

- [Microsoft Learn — How network security groups filter traffic](https://learn.microsoft.com/azure/virtual-network/network-security-group-how-it-works)
- [Microsoft Learn — Diagnose network traffic filtering](https://learn.microsoft.com/troubleshoot/azure/virtual-network/diagnose-network-traffic-filter-problem)
- [Microsoft Learn — Azure virtual machine states and billing](https://learn.microsoft.com/azure/virtual-machines/states-billing)
