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
| Containers | EKS, ECS Fargate, ECR |
| Serverless | Lambda, API Gateway, SQS, Step Functions |
| Databases | Aurora (MySQL), DynamoDB, DAX |
| Storage | S3, EFS |
| Automation | CloudFormation, Infrastructure Composer, CodePipeline, AWS CLI |
| Network | VPC, private subnets, NAT Gateway, CloudFront, Cloudflare DNS |
| Security | IAM, WAF, KMS, Secrets Manager, Parameter Store, SSL/TLS |
| Monitoring | CloudWatch, CloudTrail |

## Reports

| Report | What it covers |
|---|---|
| [Progress report](progress-report.md) | Web hosting, databases, the serverless form and monitoring |
| [Automation and security](automation-and-security-report.md) | CloudFormation, web firewall, rate limits and secret rotation |
| [Visual templates and events](visual-templates-and-events-report.md) | Infrastructure Composer, CloudFormation stacks and the tested data flow |
| [Network and scaling](network-and-scaling-report.md) | Private network, load balancer and automatic scaling |

## Weekly training reports

I came back to the same areas several times and went deeper each round. The round number is in the later reports.

| Week | Focus | Hours |
|---|---|---|
| [28 June to 2 July](weekly-reports/2026-06-28-serverless-and-cloudformation.md) | Serverless, CloudFormation, IAM and WAF | 20 |
| [5 to 9 July](weekly-reports/2026-07-05-kubernetes-and-containers.md) | EKS, containers, ECR and pod security | 13 |
| [12 to 16 July](weekly-reports/2026-07-12-scaling-and-logging.md) | Auto scaling, logging and ingress security | 12 |
| [19 to 23 July](weekly-reports/2026-07-19-fargate-networking-and-storage.md) | ECS Fargate, VPC peering, CloudFront, EFS and CloudTrail | 12 |
| [9 to 13 August](weekly-reports/2026-08-09-pipelines-and-messaging.md) | CodePipeline, S3 replication, SQS and cross-account roles | 12 |
| [23 to 27 August](weekly-reports/2026-08-23-blue-green-and-workflows.md) | Blue/green deployments, DAX and Step Functions | 12 |
