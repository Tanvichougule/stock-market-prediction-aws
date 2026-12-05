# Stock Market Prediction System Using AWS Three-Tier Architecture

## Project Overview

The Stock Market Prediction System is a cloud-based web application designed to provide users with stock market information, historical price visualizations, and estimated stock price predictions.

The project uses AWS Three-Tier Architecture to separate the presentation layer, application layer, and database layer.

## Project Objectives

- Build and deploy a professional stock market web application.
- Implement a frontend, backend, and database using a three-tier architecture.
- Host application components on Amazon EC2.
- Store application data using Amazon RDS (MySQL).
- Configure secure networking using Amazon VPC, public and private subnets, and Security Groups.
- Use an Application Load Balancer to manage incoming application traffic.
- Maintain source code and project documentation using Git and GitHub.

## Technologies and AWS Services

### Development Technologies
- HTML
- CSS
- JavaScript
- Python
- Flask
- MySQL
- Git and GitHub

### AWS Services
- Amazon VPC
- Amazon EC2
- Amazon RDS
- Internet Gateway
- NAT Gateway
- Security Groups
- Application Load Balancer
- Amazon Route 53 (optional)
- AWS Certificate Manager (optional)
- Amazon CloudWatch

## Three-Tier Architecture

### 1. Presentation Tier
The frontend provides the user interface for registration, login, stock search, charts, and prediction results.

### 2. Application Tier
The backend handles application logic, user requests, database communication, and prediction processing.

### 3. Database Tier
Amazon RDS for MySQL stores user information, stock-related records, and prediction history.

## Planned Application Features

- User registration and login
- Stock search
- Historical stock price charts
- Estimated stock price predictions
- Prediction history
- Favourite stock management

## Project Status

Currently in the planning and infrastructure setup phase. Features will be implemented and documented as the project progresses.

## Security

Sensitive credentials, private keys, and environment configuration files must not be committed to the public repository.

## Disclaimer

Stock predictions are estimates generated using historical data and a prediction model. They are not guaranteed future prices or financial advice.