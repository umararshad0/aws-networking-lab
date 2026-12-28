# AWS VPC Networking & Connectivity Troubleshooting

An AWS networking and infrastructure project focused on VPC configuration, EC2 connectivity, traffic filtering, Linux network diagnostics, and systematic troubleshooting across multiple networking layers.

The project demonstrates how AWS networking components work together to provide internet connectivity to an EC2-hosted Nginx web server, and how routing and traffic-filtering issues can be isolated through controlled failure testing.

## Problem Statement

A running application does not necessarily mean that it is reachable over a network.

Connectivity failures can occur at several layers, including route tables, Internet Gateways, Network ACLs, Security Groups, and the operating system.

Identifying the source of a failure requires more than checking whether the application is running. It requires a structured approach to validating the complete network path.

## Solution

This project implements an AWS VPC networking environment with an Ubuntu EC2 instance running Nginx.

The environment was tested by deliberately introducing network restrictions and observing their effect on external HTTP connectivity.

Two failure scenarios were investigated:

1. Security Group rules blocking inbound HTTP traffic.
2. Network ACL rules denying HTTP traffic despite the Security Group allowing it.

Linux networking commands and external connectivity tests were used to isolate the affected layer and verify the resolution.

## Architecture

![AWS Networking Lab Architecture](docs/screenshots/was-networking-lab-architecture.drawio.png)

### Network Traffic Flow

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

The route table determines the next hop for traffic. Network ACLs filter traffic at the subnet level, while Security Groups control traffic associated with the EC2 network interface.

## AWS Infrastructure

| Component | Configuration |
|---|---|
| AWS Region | `eu-north-1` |
| Availability Zone | `eu-north-1b` |
| VPC CIDR | `172.31.0.0/16` |
| Public Subnet | `172.31.32.0/20` |
| EC2 Instance Type | `t3.micro` |
| Operating System | Ubuntu 24.04 LTS |
| Network Interface | `ens5` |
| Web Server | Nginx |
| Protocol | HTTP |
| Web Port | `80` |

### VPC and Subnet Configuration

- Created a custom VPC for the networking environment.
- Configured a public subnet using `172.31.32.0/20`.
- Enabled public IPv4 address assignment.
- Deployed the subnet in Availability Zone `eu-north-1b`.

### Internet Gateway and Route Table

An Internet Gateway provides a path between the VPC and the internet when the relevant routing and instance networking requirements are satisfied.

Configured routes:

| Destination | Target | Status |
|---|---|---|
| `172.31.0.0/16` | Local | Active |
| `0.0.0.0/0` | Internet Gateway | Active |

The default route forwards internet-bound traffic to the Internet Gateway.

### EC2 Instance

The Ubuntu EC2 instance hosts the Nginx web server used for connectivity testing.

Configuration:

- Instance type: `t3.micro`.
- Operating system: Ubuntu 24.04 LTS.
- Private IPv4 address assigned dynamically.
- Network interface: `ens5`.
- Nginx configured to serve HTTP traffic on port 80.

### Security Group Configuration

Security Group: `day2-networking-sg`

Inbound rules used during testing:

| Protocol | Port | Source | Purpose |
|---|---:|---|---|
| TCP | 22 | My IP | SSH administration |
| TCP | 80 | `0.0.0.0/0` | HTTP access |

The HTTP rule was used to verify external connectivity.

For production deployments, public HTTP access should be replaced or supplemented with an appropriate HTTPS and application security design.

### Network ACL Configuration

The initial Network ACL configuration allowed inbound and outbound traffic.

| Direction | Rule | Protocol | Port | Source / Destination | Action |
|---|---:|---|---|---|---|
| Inbound | 100 | All | All | `0.0.0.0/0` | Allow |
| Outbound | 100 | All | All | `0.0.0.0/0` | Allow |

The default `*` rules act as catch-all deny rules after numbered rules are evaluated.

Network ACLs are stateless, so inbound and outbound traffic must be permitted independently.

## Connectivity Testing and Troubleshooting

The project used controlled failure scenarios to investigate how AWS traffic-filtering components affect external connectivity.

### Test 1: Security Group Blocking HTTP

**Objective:** Verify whether an EC2 instance can respond locally while external HTTP traffic is blocked.

First, Nginx was checked from the EC2 instance:

```bash
curl -I http://127.0.0.1
```

Observed response:

```text
HTTP/1.1 200 OK
```

This confirmed that Nginx was running and responding locally.

However, an HTTP request from the Mac initially failed because the EC2 Security Group did not allow inbound TCP port 80.

The following inbound rule was added:

| Setting | Value |
|---|---|
| Protocol | TCP |
| Port | 80 |
| Source | `0.0.0.0/0` |
| Action | Allow |

After the rule was added, the external HTTP request returned:

```text
HTTP/1.1 200 OK
```

**Finding:** An application can be healthy locally while external connectivity is blocked by a Security Group.

### Test 2: Network ACL Blocking HTTP

**Objective:** Demonstrate how a Network ACL can block traffic even when the Security Group allows it.

After confirming that the Security Group permitted HTTP traffic, a temporary Network ACL deny rule was added.

| Setting | Value |
|---|---|
| Rule Number | `90` |
| Protocol | TCP |
| Port | 80 |
| Source | `0.0.0.0/0` |
| Action | Deny |

The Security Group continued to allow inbound TCP port 80.

External connectivity was tested from the Mac:

```bash
curl -I --max-time 10 http://<EC2-PUBLIC-IP>
```

The request timed out.

The temporary Network ACL deny rule was then removed. Repeating the same HTTP request returned:

```text
HTTP/1.1 200 OK
```

**Finding:** A Network ACL can block subnet traffic even when the EC2 Security Group permits it.

The test also demonstrates the importance of evaluating Network ACL rules in ascending numerical order.

## Linux Networking and Diagnostics

The EC2 instance was inspected using standard Linux networking utilities.

### Network Interface Inspection

```bash
ip addr show ens5
```

This displayed the EC2 network interface and its private IPv4 address within the expected subnet.

### Routing Table Inspection

```bash
ip route
```

Relevant routes:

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

Using both local and external tests helped distinguish application-level availability from network-level reachability.

## Troubleshooting Methodology

A layer-by-layer troubleshooting process was followed:

1. Verify that the application responds locally.
2. Inspect the EC2 network interface.
3. Inspect the Linux routing table.
4. Verify the subnet route table.
5. Verify Internet Gateway attachment.
6. Inspect Network ACL rules.
7. Inspect Security Group rules.
8. Test connectivity externally.
9. Change one network control at a time.
10. Repeat the connectivity test after each change.

This method helps isolate the component responsible for a connectivity failure without changing several networking layers simultaneously.

## Screenshots and Configuration Evidence

The following screenshots document the AWS networking configuration and connectivity tests.

### VPC and Routing

![VPC and Subnets](docs/screenshots/vpc-subnets.png)

![Route Tables](docs/screenshots/route-tables.png)

### Security Groups

![Security Groups](docs/screenshots/security-groups.png)

![Web Security Group Inbound Rules](docs/screenshots/web-sg-inbound.png)

![Application Security Group Inbound Rules](docs/screenshots/app-sg-inbound.png)

![Application Security Group Outbound Rules](docs/screenshots/app-sg-outbound.png)

![Database Security Group Inbound Rules](docs/screenshots/db-sg-inbound.png)

![Database Security Group Outbound Rules](docs/screenshots/db-sg-outbound.png)

### EC2 and Connectivity Validation

![Running EC2 Instances](docs/screenshots/running-instances.png)

![Successful Connectivity Test](docs/screenshots/connection-successful.png)

![Connectivity Troubleshooting](docs/screenshots/connection-troubleshooting.png)

## Key Technical Findings

1. A running application does not guarantee external network reachability.
2. Private and public IPv4 addresses serve different networking roles.
3. Route tables determine where traffic is forwarded.
4. An Internet Gateway alone does not guarantee connectivity; routing and security configuration must also be correct.
5. Security Groups are stateful.
6. Network ACLs are stateless and evaluate numbered rules in ascending order.
7. Local service tests and external connectivity tests validate different parts of the system.
8. Changing one network layer at a time makes troubleshooting more effective.

## Security Hardening

See the [security hardening guide](docs/security-hardening.md) for recommended improvements.

## Project Scope

This repository contains project documentation, AWS configuration details, troubleshooting results, and screenshots.

The project does not currently include Terraform, CloudFormation, or deployment scripts for recreating the AWS infrastructure.

The documented CIDRs, resource settings, and security rules describe this specific lab environment and should be adapted before reuse.

The additional application and database Security Group screenshots document a broader three-tier networking design. They should not be interpreted as evidence that the Nginx troubleshooting instance was deployed as part of that complete three-tier architecture.

## Cleanup and Cost Management

Temporary AWS environments should be stopped or terminated when they are no longer required.

Resources created or modified during this project included:

- EC2 instance.
- Security Group.
- VPC networking components.
- Nginx web server.

Before deleting resources, verify that they are not required by another project.

Review AWS billing for EC2, EBS, public IPv4 addresses, and any other resources associated with the environment.

## Author

**Umar Arshad**

GitHub: [umararshad0](https://github.com/umararshad0)

Repository: [aws-networking-lab](https://github.com/umararshad0/aws-networking-lab)
