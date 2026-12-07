# EC2 & Compute

## What is Amazon EC2?

Amazon Elastic Compute Cloud (EC2) provides resizable virtual servers, called instances, in AWS.

## Key concepts

| Term | Meaning |
|---|---|
| AMI | Amazon Machine Image; a template used to launch an instance |
| Instance type | Defines the instance's compute, memory, and networking capacity |
| Key pair | Credentials used for supported instance login methods |
| Security group | Virtual firewall controlling traffic to and from supported resources |
| Elastic IP address | Static public IPv4 address allocated to an AWS account |

## Pricing models

- **On-Demand** — pay for compute capacity without a long-term commitment.
- **Reserved Instances** — a billing discount in exchange for a commitment, subject to the offering's terms.
- **Spot Instances** — use spare EC2 capacity at a discounted price; capacity can be interrupted.
- **Savings Plans** — commitment-based pricing discounts for eligible usage.

Discounts and terms vary by offering and can change; check current AWS pricing before making cost decisions.

## Other compute services

- **AWS Lambda** — runs code in response to events without managing servers.
- **Amazon ECS / Amazon EKS** — container orchestration services.
- **AWS Fargate** — serverless compute for containers.
- **AWS Elastic Beanstalk** — managed application deployment service.

## Practical lab notes

The course material includes EC2 exercises involving VPC/network setup, instance launch, user data, Apache installation, web-page testing, and troubleshooting. Add the exact steps you performed and your own screenshots under [Labs/EC2](../Labs/EC2/README.md).
