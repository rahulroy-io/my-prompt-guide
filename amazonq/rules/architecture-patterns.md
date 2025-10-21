# AWS Architecture Patterns

## Microservices Architecture
- Use Amazon ECS or EKS for container orchestration
- Implement API Gateway for service mesh communication
- Use Application Load Balancer for traffic distribution
- Implement circuit breaker pattern with AWS App Mesh

## Serverless Architecture
- Prefer AWS Lambda for event-driven workloads
- Use Step Functions for workflow orchestration
- Implement DLQ (Dead Letter Queues) for error handling
- Use EventBridge for event routing and processing

## Data Architecture
- Use Amazon RDS for relational databases with Multi-AZ deployment
- Implement DynamoDB for NoSQL requirements with proper partition key design
- Use S3 for object storage with appropriate storage classes
- Implement data lifecycle policies and backup strategies

## Integration Patterns
- Use SQS for asynchronous messaging
- Implement SNS for pub/sub messaging patterns
- Use EventBridge for event-driven architectures
- Implement proper retry and backoff strategies

## High Availability and Disaster Recovery
- Deploy across multiple Availability Zones
- Implement cross-region replication for critical data
- Use Route 53 for DNS failover
- Create and test disaster recovery procedures regularly