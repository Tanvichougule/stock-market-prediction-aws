# AWS Application Load Balancer Configuration

## Purpose
The Application Load Balancer distributes incoming
HTTP requests to the frontend EC2 instances.

## Configuration
- Name: Stock-Application-ALB
- Type: Application Load Balancer
- Scheme: Internet-facing
- VPC: StockPrediction-VPC
- Listener: HTTP port 80
- Target Group: Stock-Frontend-TG

## Target Group
- Target type: Instances
- Protocol: HTTP
- Port: 80
- Registered target: Stock-Frontend-EC2
- Health check path: /

## Testing
The frontend EC2 instance successfully passed
the target group health check.

The website was also successfully accessed
using the ALB DNS name.