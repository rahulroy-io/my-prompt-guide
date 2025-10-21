# AWS Coding Standards

## Infrastructure as Code (IaC)
- Use AWS CDK or CloudFormation for infrastructure provisioning
- Follow AWS Well-Architected Framework principles
- Implement least privilege access with IAM roles and policies
- Use AWS Config for compliance monitoring

## Security Best Practices
- Never hardcode credentials in source code
- Use AWS Secrets Manager or Parameter Store for sensitive data
- Implement encryption at rest and in transit
- Enable AWS CloudTrail for audit logging
- Use VPC endpoints for private AWS service access

## Python/Lambda Development
- Use boto3 with proper error handling and retries
- Implement structured logging with AWS CloudWatch
- Set appropriate timeout and memory configurations
- Use environment variables for configuration
- Follow AWS Lambda best practices for cold start optimization

## Monitoring and Observability
- Implement AWS X-Ray tracing for distributed applications
- Use CloudWatch metrics and alarms for monitoring
- Create comprehensive dashboards for operational visibility
- Implement proper error handling and alerting

## Cost Optimization
- Use appropriate instance types and sizes
- Implement auto-scaling where applicable
- Use AWS Cost Explorer and Budgets for cost monitoring
- Tag all resources for cost allocation and management