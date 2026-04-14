# Jenkins CI/CD Pipeline Template

This repository contains a generic Jenkins pipeline for building, testing, and deploying a Docker-based application.

## Features

- Maven build with unit and integration tests
- JaCoCo coverage reporting
- Docker image build
- Deployment via Docker Compose
- Optional remote deployment via SSH
- Parameterized pipeline (local / remote / none)

---

## ⚠️ Important

This repository is a **template**.

You must configure your own:

- Jenkins credentials
- Remote server access
- Environment variables
- Secrets and tokens

---

## Required Jenkins Configuration

### 1. Credentials

Create the following credentials in Jenkins:

| ID                  | Type        | Description |
|--------------------|------------|-------------|
| `remote-ssh-key`   | SSH key     | SSH access to your server |
| `app-space-id`     | Secret text | Application ID |
| `app-access-token` | Secret text | API token |

---

### 2. Environment Variables

Configure these in Jenkins (Global or Job level):

