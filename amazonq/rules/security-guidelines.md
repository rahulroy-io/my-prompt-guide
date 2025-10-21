# AWS Security Guidelines

## Identity and Access Management
- Use IAM roles instead of IAM users for applications
- Implement least privilege principle for all permissions
- Use AWS Organizations SCPs for account-level controls
- Enable MFA for all human users
- Regularly rotate access keys and review permissions

## Data Protection
- Encrypt all data at rest using AWS KMS
- Use SSL/TLS for data in transit
- Implement proper key management with KMS key rotation
- Use AWS Secrets Manager for database credentials
- Never log sensitive information (PII, credentials, tokens)

## Network Security
- Use VPC with private subnets for sensitive workloads
- Implement Security Groups as stateful firewalls
- Use NACLs for additional network-level security
- Enable VPC Flow Logs for network monitoring
- Use AWS WAF for web application protection

## Compliance and Auditing
- Enable AWS CloudTrail in all regions
- Use AWS Config for compliance monitoring
- Implement AWS GuardDuty for threat detection
- Use AWS Security Hub for centralized security findings
- Regular security assessments and penetration testing

## Application Security
- Validate and sanitize all user inputs
- Use parameterized queries to prevent SQL injection
- Implement proper session management
- Use AWS Cognito for user authentication and authorization
- Regular dependency scanning and updates