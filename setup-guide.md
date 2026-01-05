# Setup Guide: GitHub Actions → EC2 Deployment

## Step 1: Prepare EC2
- Use Ubuntu 22.04 or Amazon Linux
- Install Docker and Docker Compose
- Open ports: 22 and application port (e.g. 3000)

## Step 2: Create SSH Key
Generate SSH key locally:
ssh-keygen -t rsa -b 4096

Add public key to EC2:
~/.ssh/authorized_keys

## Step 3: Add GitHub Secrets
Go to GitHub → Settings → Secrets → Actions

Add:
EC2_HOST = EC2 public IP or domain
EC2_USER = ubuntu
EC2_SSH_KEY = private SSH key content

## Step 4: Configure Environment
Copy `.env.example` to `.env`
Update values if required

## Step 5: Deploy
Push code to main branch:
git push origin main

GitHub Actions will deploy automatically.

## Access Application
http://EC2_PUBLIC_IP:3000
or configured domain

