# Lecture 01 – Apache2, Firewall Rules and Introduction to VPC

**Course:** GCP Zero to Production  
**Section 04:** VPC Networking  
**Instructor:** Rushi  
**Training:** RushiInfotech

---

## 1. What is Apache2?

Apache2 is a web server used to serve websites and web applications.

## 2. Important port numbers

| Service | Protocol | Default port |
|---|---|---|
| SSH (Linux) | TCP | 22 |
| Apache2 (HTTP) | TCP | 80 |
| HTTPS | TCP | 443 |
| MySQL | TCP | 3306 |
| Windows RDP | TCP | 3389 |
| Jenkins (HTTP) | TCP | 8080 |

## 3. Install Apache2 on Ubuntu

Connect to a separate test VM using SSH.

```bash
sudo apt-get update
sudo apt-get install apache2 -y
sudo systemctl status apache2
```

Press `q` to exit the status screen.

Verify locally:

```bash
curl http://localhost
```

## 4. Access Apache2 from Chrome

Copy the VM's external IP address and open:

```text
http://EXTERNAL_IP:80
```

If the browser cannot connect, verify the service and firewall rule. A timeout may indicate blocked traffic; an HTTP 403 means the web server received the request but denied access.

## 5. Allow port 80 in the firewall

Navigate to **VPC network → Firewall → Create firewall rule**.

| Parameter | Example |
|---|---|
| Name | `allow-apache-http` |
| Network | `default` (or the VM's VPC) |
| Direction | Ingress |
| Action | Allow |
| Targets | Specified target tags |
| Target tag | `apache-server` |
| Source IPv4 ranges | Your public IPv4 address /32 |
| Protocol and port | TCP: 80 |

Add the network tag `apache-server` to the test VM and save the rule.

Refresh the browser to see the Apache2 default page. Ensure the VM's OS firewall also permits HTTP if enabled.

```mermaid
flowchart LR
    A[Chrome browser] --> B[VPC firewall TCP 80]
    B --> C[Apache2 web server]
    classDef blue fill:#e8f0fe,stroke:#4285f4,color:#173b63
    class A,B,C blue
```

> For a public website, HTTP may be open to all IPv4 sources (0.0.0.0/0). For a lab, restrict the source to your own IP. Never expose MySQL, RDP or Jenkins directly to the entire internet.

## 6. What is VPC?

VPC stands for **Virtual Private Cloud**.

It is a virtual network used to connect Google Cloud resources securely using subnets, IP addresses, routes and firewall rules.

## 7. Default VPC vs Custom VPC

| Default VPC | Custom VPC (custom mode) |
|---|---|
| Created automatically unless disabled | Created by the administrator |
| Auto-created regional subnets | Subnets created manually |
| Predefined IP ranges | IP ranges chosen by us |
| Preconfigured firewall rules | Required allow rules configured by us |
| Convenient for basic labs | Preferred for planned production networks |

## 8. Why maintain our own VPC?

**Real-time example:** Banking application

- Development, QA and production can use separate networks.
- We decide the subnet IP ranges.
- We control access between application and database servers.
- We avoid overlapping IP ranges when connecting other networks.

Delete the temporary firewall rule and unused test VM after the lab.

**Next lecture:** Creating a custom VPC and subnets.

## References

- [Google Cloud VPC networks](https://docs.cloud.google.com/vpc/docs/vpc)
- [Google Cloud firewall rules](https://docs.cloud.google.com/firewall/docs/using-firewalls)
