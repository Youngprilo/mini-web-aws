# AWS High Availability Web Infrastructure

Provisioned a fault-tolerant web infrastructure on AWS demonstrating core HA patterns used in production environments — traffic distribution across multiple availability zones, automated health checking, and proactive resource monitoring.

## Architecture

```
Users → Application Load Balancer → Target Group → EC2 instances (x2)
                                                         ↑
                                                    CloudWatch
```

## Infrastructure Components

**Compute**
- Two EC2 instances (Amazon Linux 2023) across the same VPC, bootstrapped via user data scripts to install and configure Apache on first boot
- Instances registered to a Target Group with HTTP health checks on `/`

**Networking & Load Balancing**
- Internet-facing Application Load Balancer spanning multiple Availability Zones (eu-west-2a, 2b, 2c)
- Round-robin traffic distribution across healthy targets
- Security Group enforcing least-privilege access — HTTP (80) open to 0.0.0.0/0, SSH (22) scoped to a single trusted IP

**Monitoring & Alerting**
- CloudWatch alarm on EC2 CPUUtilization with a static threshold of 80%
- SNS topic configured to trigger email notification on alarm state change

## Key Concepts Demonstrated

- Separation of the load balancing layer from the compute layer via Target Groups
- Instance bootstrapping with user data to eliminate manual configuration
- Health check-driven traffic routing — unhealthy targets are automatically removed from rotation
- Least-privilege security group design
- Metric-based alerting as a foundation for incident response

## Region

eu-west-2 (London)

## Notes

ALB DNS-based access only — no custom domain or HTTPS configured. A production extension of this would add an ACM certificate, HTTPS listener, and HTTP→HTTPS redirect rule on the ALB.
