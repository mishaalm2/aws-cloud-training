# aws-cloud-training

What I built on AWS while training for the Cloud Computing skill at **WorldSkills Shanghai 2026**. I was the reserve (backup) competitor and prepared for the whole competition.

This repo is a written record. The apps ran on AWS and I didn't keep their code.

## Serverless form

A web page sends a form to a Python function, which saves it to a database. No server to manage.

```mermaid
graph LR
  P["Web form<br/>HTML/CSS"] -->|POST| G["API Gateway"]
  G --> L["Lambda<br/>Python 3.12, boto3"]
  L --> D[("DynamoDB")]
  L -.-> C["CloudWatch logs"]
```

## Web server with a database

```mermaid
graph LR
  U["Browser"] -->|HTTPS| F["Cloudflare<br/>DNS and TLS"]
  F --> N["EC2, Ubuntu<br/>Nginx reverse proxy"]
  N --> S["Spring Boot app<br/>Java"]
  S --> A[("Aurora MySQL")]
```

## Private network that scales

The servers have no direct internet access. Visitors reach them only through the load balancer.

```mermaid
graph LR
  U["Visitors"] --> B["Application<br/>Load Balancer"]
  B --> E["EC2 servers<br/>private subnets"]
  E --> A[("Aurora MySQL")]
  E --> N["NAT Gateway<br/>updates only"]
  W["CloudWatch<br/>CPU use"] -.->|"adds or removes servers"| E
```

## Services I used

| Area | Service |
|---|---|
| Servers | EC2 (Ubuntu), Nginx, Auto Scaling, Application Load Balancer |
| Serverless | Lambda, API Gateway |
| Databases | Aurora (MySQL), DynamoDB |
| Infrastructure as code | CloudFormation, AWS CLI |
| Network | VPC, private subnets, NAT Gateway, Cloudflare DNS |
| Security | IAM, WAF, KMS, Secrets Manager, Parameter Store, SSL/TLS |
| Monitoring | CloudWatch |

## Reports

| Report | What it covers |
|---|---|
| [Progress report](progress-report.md) | Web hosting, databases, the serverless form and monitoring |
| [Automation and security](automation-and-security-report.md) | CloudFormation, web firewall, rate limits and secret rotation |
| [Network and scaling](network-and-scaling-report.md) | Private network, load balancer and automatic scaling |

My weekly training plan for July and August 2026 also covered containers (EKS, ECS Fargate, ECR), CodePipeline, SQS, Step Functions, CloudFront and CloudTrail.
