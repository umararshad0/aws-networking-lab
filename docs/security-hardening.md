# Security Hardening Guide

Recommendations for anyone rebuilding this lab. They have not been applied to or tested on the original environment.

## Administrative access

- Limit SSH (TCP 22) to a single trusted /32 address, and update it when that address changes.
- Consider AWS Systems Manager Session Manager, which needs no inbound SSH rule. The instance needs the SSM Agent, an IAM role and outbound access to the service.
