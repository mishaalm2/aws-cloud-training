# AWS architecture: practical scenarios

This document details the practical implementation of core AWS architectures: resilient, secure and scalable environments built with separate network layers and automated resource management.

## 1. Relational database
- Provisioned an Amazon Aurora (MySQL) cluster as the central backend, with automated failover.

## 2. Secret management
- Replaced hardcoded passwords with AWS Systems Manager Parameter Store.
- Credentials are encrypted at rest with AWS KMS (AES-256) and fetched while the application runs.

## 3. Network isolation
- **Subnets:** Designed a VPC where the EC2 servers sit in private subnets with no direct internet access.
- **Routing:** Outbound traffic for updates goes through a NAT Gateway.
- **Filtering:** Security groups drop any traffic that doesn't come from the load balancer.

## 4. Automatic scaling
- CloudWatch monitors average CPU use, and the Auto Scaling group adds or removes servers in response, up to 3 nodes.

## 5. Load balancing
- An internet-facing Application Load Balancer separates the servers from external traffic.
- EC2 launch templates install Nginx on every new Ubuntu server, which then registers with the load balancer.
