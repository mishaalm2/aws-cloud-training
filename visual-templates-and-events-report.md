# WorldSkills Cloud Computing: progress report 2, final version

This report covers resilient environments, event-driven microservices, secure programmatic access and infrastructure as code built visually.

## 1. Infrastructure as code
- **Visual builder:** Designed the serverless architecture in AWS Infrastructure Composer, which generated validated CloudFormation YAML templates.
- **CloudFormation stacks:** Deployed the generated templates as stacks.
- **Template storage:** Kept the templates in an Amazon S3 bucket so deployments can be repeated.

## 2. High availability and network resilience
- **Several Availability Zones:** Designed a VPC across multiple zones, with public entry points separate from private backend resources.
- **Elastic compute:** Linked Auto Scaling groups to Application Load Balancers to follow live traffic.

## 3. Event-driven architecture and data
- **AWS Lambda:** Moved the backend to Python functions that process POST requests from API Gateway.
- **Amazon DynamoDB:** Created a table that stores form submissions.
- **Validation:** Tested the full path from user input, through Lambda, to an item saved in DynamoDB.
