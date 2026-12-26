# AdventureLog Application

## Overview

This repository contains the application source code, containerization configurations and continuous integration pipelines for the AdventureLog EKS project.

The project aims to deploy AdventureLog on Amazon EKS using cloud-native technologies and DevOps best practices.

## Application Architecture

- **Frontend:** SvelteKit
- **Backend:** Django
- **Database:** PostgreSQL hosted on Amazon RDS
- **Object Storage:** Amazon S3
- **Container Registry:** Amazon ECR
- **Hosting:** Amazon EKS

## Repository Responsibilities

- Application source code
- Custom frontend and backend Dockerfiles
- Local integration testing using Docker Compose
- Application and integration testing
- Container image security scanning
- Container image builds and publishing
- Application CI pipelines using GitHub Actions

AWS infrastructure, Kubernetes manifests, platform services and GitOps configurations are managed separately in the AdventureLog infrastructure repository.

## Upstream Source and Licensing

This application is based on the open-source [AdventureLog](https://github.com/seanmorley15/AdventureLog) project developed by Sean Morley and its contributors.

The original application is licensed under GPL-3.0. Refer to `LICENSE` and `UPSTREAM.md` for licensing, attribution and imported revision information.

