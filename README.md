# ResolveDesk – Jenkins CI/CD Pipeline

![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-red)
![Docker](https://img.shields.io/badge/Containerization-Docker-blue)
![Node.js](https://img.shields.io/badge/Runtime-Node.js-green)
![Platform](https://img.shields.io/badge/Platform-RHEL%209-red)
![Pipeline](https://img.shields.io/badge/Pipeline-Success-brightgreen)

## Project Overview

ResolveDesk is an IT Helpdesk Ticket Management System integrated with a Jenkins-based Continuous Integration and Continuous Deployment (CI/CD) pipeline.

This project was developed as part of the Elevate Labs DevOps Internship – Task 2.

The objective is to automate application checkout, dependency installation, testing, Docker image building, container deployment and application health verification using Jenkins.

## Architecture

Developer → GitHub → Jenkins → Automated Testing → Docker Build → Container Deployment → Health Verification

## Technology Stack

- **Operating System:** Red Hat Enterprise Linux 9
- **Runtime:** Node.js 22
- **Package Manager:** npm
- **Backend:** Node.js and Express.js
- **Testing:** Jest
- **CI/CD:** Jenkins 2.568.3
- **Containerization:** Docker
- **Version Control:** Git and GitHub
- **Pipeline Language:** Groovy (Declarative Pipeline)

## Jenkins Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves source code from GitHub |
| Install Dependencies | Installs packages using `npm ci` |
| Test | Executes automated Jest test cases |
| Build | Builds a Docker image |
| Deploy | Deploys the application as a Docker container |
| Verify | Checks the application health endpoint |

## Jenkins Automation

The pipeline is defined in the `Jenkinsfile`.

Features implemented:

- Declarative Jenkins pipeline
- GitHub source code integration
- SCM polling for automatic change detection
- Automated dependency installation
- Automated application testing
- Docker image creation with build-number tags
- Automated container deployment
- Application health verification
- Pipeline timeout and build history management

SCM polling configuration:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Jenkins checks the GitHub repository approximately every two minutes for changes.

## Docker Configuration

**Docker image:**

`resolvedesk-jenkins:latest`

**Container name:**

`resolvedesk-jenkins`

**Port mapping:**

`127.0.0.1:3003:3000`

**Persistent volume:**

`resolvedesk-jenkins-data`

The Docker volume preserves ticket data across container replacements.

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | ResolveDesk dashboard |
| `/health` | Application health check |
| `/api/tickets` | Ticket management API |
| `/api/stats` | Ticket statistics |

Application URL: `http://localhost:3003`

Health check:

```bash
curl http://localhost:3003/health
```

Expected response:

```json
{"status":"ok"}
```

## Pipeline Execution Results

The Jenkins pipeline was successfully executed twice.

| Build | Trigger | Result |
|---|---|---|
| Build #1 | Initial manual execution | SUCCESS |
| Build #2 | GitHub commit detected through SCM polling | SUCCESS |

All pipeline stages completed successfully, including automated testing, Docker image building, deployment and health verification.

## Screenshots

Add your project evidence to the `screenshots/` directory.

Recommended screenshots:

1. `jenkins-build-1-stage-view.png`
2. `jenkins-build-2-stage-view.png`
3. `jenkins-build-2-console-output.png`
4. `resolvedesk-dashboard.png`
5. `docker-container-status.png`

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Arunkrishna02/resolvedesk-jenkins-cicd.git
cd resolvedesk-jenkins-cicd
```

Install dependencies:

```bash
npm ci
```

Run automated tests:

```bash
npm test
```

Build the Docker image:

```bash
docker build -t resolvedesk-jenkins:latest .
```

Run the container:

```bash
docker run -d \
  --name resolvedesk-jenkins \
  -p 127.0.0.1:3003:3000 \
  -e SEED_DEMO=true \
  -v resolvedesk-jenkins-data:/app/data \
  resolvedesk-jenkins:latest
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Jenkins installation and configuration
- Declarative Jenkins pipelines
- Groovy pipeline syntax
- GitHub integration and SCM polling
- Automated testing
- Docker image creation
- Container deployment on RHEL
- Application health monitoring
- CI/CD troubleshooting

## Repository

GitHub: https://github.com/Arunkrishna02/resolvedesk-jenkins-cicd

## Internship

**Organization:** Elevate Labs  
**Program:** DevOps Internship  
**Task:** Task 2 – Create a Simple Jenkins Pipeline for CI/CD

---

Developed as a hands-on DevOps learning project.
