# Security Hardening Guide

Recommendations for anyone rebuilding this lab. They have not been applied to or tested on the original environment.

## Administrative access

- Limit SSH (TCP 22) to a single trusted /32 address, and update it when that address changes.
- Consider AWS Systems Manager Session Manager, which needs no inbound SSH rule. The instance needs the SSM Agent, an IAM role and outbound access to the service.

## Web traffic

- Serve public traffic over HTTPS (TCP 443) with a valid certificate. Opening the port alone does not configure TLS.
- Once HTTPS works, redirect HTTP to HTTPS.

## Instance metadata

- Require IMDSv2 on EC2 instances.

## Network visibility

- Enable VPC Flow Logs to record accepted and rejected traffic, and set a retention period to control cost.
