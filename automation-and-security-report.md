# Cloud Computing: progress report 2

This report documents the automation, advanced security, and high-availability configurations applied to the cloud infrastructure.

## 1. Infrastructure as code with CloudFormation
- **AWS CloudFormation:** Authored YAML templates to define and provision the API Gateway, Lambda functions, and DynamoDB tables.
- **AWS CLI:** Deployed templates from the command line (`aws cloudformation deploy`).
- **Stack management:** Replaced manual console configuration, which prevents configuration drift and lets the environment be recreated.

## 2. Serverless high availability
- **DynamoDB global tables:** Replaced single-region databases with active-active cross-region replication, which protects against regional failures.
- **API Gateway and Lambda concurrency:** Configured the architecture to handle many concurrent requests without managing servers.
- **No single point of failure:** AWS distributes traffic across multiple isolated Availability Zones.

## 3. Application security and traffic filtering
- **AWS WAF:** Attached a web application firewall to the API Gateway to inspect incoming HTTP/HTTPS traffic.
- **Threat mitigation:** Created Web ACL rules to block SQL injection, cross-site scripting and malicious bots.
- **Rate limiting:** Used API throttling and rate-based rules to drop floods of requests.

## 4. Secret management and rotation
- **AWS Secrets Manager:** Stored database connection strings and external API keys outside the source code.
- **Automatic rotation:** Configured rotation policies that change passwords on a schedule.
- **Runtime retrieval:** Lambda functions use IAM execution roles to request secrets while running, which keeps them out of logs and code.
