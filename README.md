# GitHub Actions → EC2 Docker Deployment Template

This template provides a simple and production-ready CI/CD pipeline
to deploy applications to an AWS EC2 instance using Docker and GitHub Actions.

## Features
- GitHub Actions CI/CD
- Docker & Docker Compose
- SSH-based secure deployment
- No AWS credentials required
- Works with Linux EC2 (Ubuntu / Amazon Linux)

## Architecture
GitHub → GitHub Actions → SSH → EC2 → Docker Container

## Requirements
- AWS EC2 (Linux)
- Docker & Docker Compose installed
- GitHub repository
- SSH access to EC2

## How It Works
Every push to the `main` branch:
1. GitHub Actions runs
2. Code is synced to EC2
3. Docker image is rebuilt
4. Container is restarted automatically

See `setup-guide.md` for full instructions.

