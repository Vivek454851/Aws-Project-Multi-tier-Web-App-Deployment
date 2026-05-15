# Multi-Tier Web App Deployment

## Project Overview
AWS infrastructure setup for deploying a Multi-Tier Web Application by separating the application into Frontend, Backend, and Database layers.

## AWS Services Used
- Amazon EC2
- Amazon RDS
- Application Load Balancer
- Security Groups
- boto3

## Features
- Separate Frontend and Backend architecture
- Managed database using Amazon RDS
- Load balancing for better availability
- Secure communication between tiers
- Scalable and reliable cloud deployment

## Tech Stack
- Python
- boto3
- AWS Cloud Services

## Architecture
Users → Load Balancer → Frontend EC2 → Backend EC2 → Amazon RDS

## Purpose
This project demonstrates how to deploy a scalable and secure multi-tier web application using AWS cloud services.

## Setup Steps
1. Configure AWS CLI
2. Install boto3
3. Launch Frontend and Backend EC2 instances
4. Create Amazon RDS database
5. Configure Load Balancer
6. Connect application with database
7. Run deployment scripts

## Install Dependencies
```bash
pip install boto3
