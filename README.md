# AWS VPC Networking & Connectivity Troubleshooting

A hands-on AWS infrastructure project demonstrating VPC networking, EC2 connectivity, traffic filtering, and systematic network troubleshooting.

## Project Overview

Designed and configured an AWS networking environment to provide internet connectivity to an Ubuntu EC2 instance hosting an Nginx web server.

The project demonstrates how network traffic moves through AWS networking components and how connectivity failures can be isolated across routing, Network ACLs, and Security Groups.

**Key areas:**
- AWS VPC and subnet configuration
- Internet Gateway and route table configuration
- EC2 networking and Nginx deployment
- Security Groups and Network ACLs
- Linux network diagnostics
- Controlled connectivity failure testing
- Layer-by-layer troubleshooting

## Architecture

![AWS Networking Lab Architecture](docs/screenshots/was-networking-lab-architecture.drawio.png)

### Traffic Flow

```text
Internet Client
      |
      v
Internet Gateway
      |
      v
VPC: 172.31.0.0/16
      |
      v
Route Table
      |
      v
Public Subnet: 172.31.32.0/20
      |
      v
Network ACL
      |
      v
Security Group
      |
      v
EC2 Instance
      |
      v
Nginx :80
      |
      v
HTTP Response
```

The route table determines where traffic is routed. Network ACLs and Security Groups control traffic at different networking layers.

## AWS Infrastructure

| Component | Configuration |
|---|---|
| Region | `eu-north-1` |
| Availability Zone | `eu-north-1b` |
| VPC CIDR | `172.31.0.0/16` |
| Public Subnet | `172.31.32.0/20` |
| EC2 Instance | `t3.micro` |
| Operating System | Ubuntu 24.04 LTS |
| Network Interface | `ens5` |
| Web Server | Nginx |
| Web Protocol | HTTP |
| Web Port | `80` |

### VPC and Subnet

- Custom VPC created for the project.
- Public subnet configured with CIDR `172.31.32.0/20`.
- Public IPv4 address assignment enabled.
- Subnet deployed in Availability Zone `eu-north-1b`.

### Internet Gateway and Route Table

The Internet Gateway provides the VPC with a path to the internet.

Configured routes:

| Destination | Target | Status |
|---|---|---|
| `172.31.0.0/16` | Local | Active |
| `0.0.0.0/0` | Internet Gateway | Active |

### EC2 Instance

- Instance type: `t3.micro`
- Operating system: Ubuntu 24.04 LTS
- Private IPv4 address assigned dynamically
- Network interface: `ens5`
- Nginx configured as the HTTP web server

### Security Group

Security Group: `day2-networking-sg`

Inbound rules used during testing:

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| TCP | 22 | My IP | SSH administration |
| TCP | 80 | `0.0.0.0/0` | HTTP access |

The HTTP rule was used to validate external connectivity in this lab. Production deployments should restrict access to trusted sources or use an appropriate load-balancing and application security design.

### Network ACL

The initial lab configuration used the following rules:

| Direction | Rule | Protocol | Port | Source/Destination | Action |
|---|---:|---|---|---|---|
| Inbound | 100 | All | All | `0.0.0.0/0` | Allow |
| Outbound | 100 | All | All | `0.0.0.0/0` | Allow |

The default `*` rules act as catch-all deny rules after the numbered rules are evaluated.

## Connectivity Testing and Troubleshooting

### Test 1 — Security Group Blocking HTTP

The Nginx service was running on the EC2 instance.

Local validation:

```bash
curl -I http://127.0.0.1
```

The EC2 instance returned:

```text
HTTP/1.1 200 OK
```

This confirmed that Nginx was responding locally.

However, an HTTP request from the Mac initially failed because TCP port 80 was not allowed by the EC2 Security Group.

The following inbound rule was added:

- Protocol: TCP
- Port: 80
- Source: `0.0.0.0/0`
- Action: Allow

After the rule was added, the external HTTP request returned:

```text
HTTP/1.1 200 OK
```

**Result:** Confirmed that a service can be healthy locally while external connectivity is blocked by a Security Group.

### Test 2 — Network ACL Blocking HTTP

After confirming that the Security Group allowed HTTP traffic, a temporary Network ACL deny rule was added:

| Setting | Value |
|---|---|
| Rule number | `90` |
| Protocol | TCP |
| Port | 80 |
| Source | `0.0.0.0/0` |
| Action | Deny |

The Security Group continued to allow TCP port 80.

External connectivity was tested from the Mac:

```bash
curl -I --max-time 10 http://<EC2-PUBLIC-IP>
```

The request timed out.

The temporary Network ACL deny rule was then removed. The same HTTP request subsequently returned:

```text
HTTP/1.1 200 OK
```

**Result:** Demonstrated that a Network ACL can block traffic even when the Security Group allows it.

### Networking Concepts Demonstrated

- **Security Groups:** Stateful traffic filtering associated with an instance's network interface.
- **Network ACLs:** Stateless traffic filtering at the subnet level.
- **Route Tables:** Determine the next hop for network traffic.
- **Internet Gateway:** Enables internet connectivity for appropriately configured VPC resources.

## Linux Networking and Diagnostics

The EC2 instance was inspected using standard Linux networking commands.

### Network Interface Inspection

```bash
ip addr show ens5
```

The interface showed the EC2 private IPv4 address within the expected subnet.

### Routing Table Inspection

```bash
ip route
```

The important routes were:

```text
default via <SUBNET-GATEWAY> dev ens5
172.31.32.0/20 dev ens5
```

The default route directs traffic outside the local subnet through the subnet gateway.

### Local Service Validation

```bash
curl -I http://127.0.0.1
```

This verified that Nginx was responding locally.

### External Connectivity Validation

```bash
curl -I --max-time 10 http://<EC2-PUBLIC-IP>
```

This tested HTTP connectivity from the Mac to the EC2 instance.

## Troubleshooting Methodology

The project used a layered troubleshooting process:

1. Verify the application locally.
2. Inspect the EC2 network interface.
3. Inspect the Linux routing table.
4. Verify the subnet route table.
5. Verify the Internet Gateway.
6. Inspect Network ACL rules.
7. Inspect Security Group rules.
8. Test connectivity externally.
9. Change one network control at a time.
10. Retest after each configuration change.

This approach helps isolate the component responsible for a connectivity failure without changing multiple networking layers simultaneously.

## Screenshots and Configuration Evidence

### VPC and Routing

![VPC Subnets](docs/screenshots/vpc-subnets.png)

![Route Tables](docs/screenshots/route-tables.png)

### Security Groups

![Security Groups](docs/screenshots/security-groups.png)

![Web Security Group Inbound](docs/screenshots/web-sg-inbound.png)

![Application Security Group Inbound](docs/screenshots/app-sg-inbound.png)

![Application Security Group Outbound](docs/screenshots/app-sg-outbound.png)

![Database Security Group Inbound](docs/screenshots/db-sg-inbound.png)

![Database Security Group Outbound](docs/screenshots/db-sg-outbound.png)

### EC2 and Connectivity Validation

![Running EC2 Instances](docs/screenshots/running-instances.png)

![Successful Connectivity Test](docs/screenshots/connection-successful.png)

![Connectivity Troubleshooting](docs/screenshots/connection-troubleshooting.png)

## Key Technical Findings

1. A running application does not guarantee external network reachability.
2. Private and public IP addresses serve different networking roles.
3. Route tables determine where traffic is forwarded.
4. Security Groups are stateful.
5. Network ACLs are stateless and evaluate numbered rules in ascending order.
6. Local service testing and external connectivity testing validate different parts of the system.
7. Changing one network layer at a time makes troubleshooting more effective.

## Project Scope

This repository contains the project documentation, configuration details, troubleshooting results, and screenshots.

It does not currently include Terraform, CloudFormation, or deployment scripts for recreating the AWS infrastructure.

The CIDRs and settings documented here describe this specific lab environment and should be adapted before reuse.

## Cleanup and Cost Management

For temporary AWS lab environments, unused resources should be stopped or terminated to avoid unnecessary charges.

Resources created or modified during this project included:

- EC2 instance
- Security Group
- VPC networking components
- Nginx web server

Before deleting resources, verify that they are not required by another project.

## Author

**Umar Arshad**

[GitHub Profile](https://github.com/umararshad0)
