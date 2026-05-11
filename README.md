# Mini Web Project - AWS

A simple static website deployed on AWS with high availability and monitoring.

## Architecture

- **EC2** - Two Amazon Linux 2023 instances running Apache HTTP server
- **Application Load Balancer** - Distributes traffic across both instances (round-robin)
- **Target Group** - Health checks and traffic routing to EC2 instances
- **Security Group** - HTTP (80) open to public, SSH (22) restricted to my IP
- **CloudWatch** - CPU utilisation alarm triggers at >80% via SNS email notification

## Region

eu-west-2 (London)

## What I learned

- How to launch and configure EC2 instances with user data scripts
- How an Application Load Balancer distributes traffic across multiple instances
- How Target Groups connect a Load Balancer to EC2 instances
- How CloudWatch monitors EC2 metrics and triggers alarms via SNS
