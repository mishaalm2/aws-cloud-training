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

## Services I used

| Area | Service |
|---|---|
| Servers | EC2 (Ubuntu), Nginx |
| Serverless | Lambda, API Gateway |
| Databases | Aurora (MySQL), DynamoDB |
| Network and security | Cloudflare DNS, SSL/TLS |
| Monitoring | CloudWatch |

The full list of milestones is in [progress-report.md](progress-report.md).
