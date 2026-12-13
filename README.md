# ResolveDesk – Jenkins CI/CD Pipeline

![Jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-red)
![Docker](https://img.shields.io/badge/Containerization-Docker-blue)
![Node.js](https://img.shields.io/badge/Runtime-Node.js-green)
![Platform](https://img.shields.io/badge/Platform-RHEL%209-red)
![Pipeline](https://img.shields.io/badge/Pipeline-Declarative-blue)

## Project Overview

ResolveDesk is an IT Helpdesk Ticket Management System integrated with a Jenkins-based Continuous Integration and Continuous Deployment (CI/CD) pipeline.

This project was developed as part of the Elevate Labs DevOps Internship – Task 2.

The objective is to automate application checkout, dependency installation, testing, Docker image building, container deployment, and health verification using Jenkins.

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
| Checkout | Retrieves source code from GitHub using `checkout scm` |
| Trigger Evidence | Prints the Jenkins build cause and indicates whether SCM polling triggered the build |
| Install Dependencies | Checks the required Node.js version and installs packages using `npm ci` |
| Test | Executes automated Jest test cases |
| Build | Builds Docker images with the Jenkins build number and `latest` tags |
| Deploy | Replaces and starts the ResolveDesk Docker container |
| Verify | Checks the application endpoint and waits for Docker health status `healthy` |

## Jenkins Automation

The pipeline is defined in the root-level `Jenkinsfile`.

Features implemented:

- Declarative Jenkins pipeline
- GitHub source-code integration
- SCM polling for automatic change detection
- Build-cause logging for SCM polling evidence
- Node.js engine-version validation
- Automated dependency installation and Jest testing
- Docker image creation with build-number tags
- Automated container deployment
- Persistent Docker volume for application data
- Application endpoint and Docker health verification
- Pipeline timeout, concurrent-build protection, and build-history management

### SCM polling configuration

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Jenkins polls the configured GitHub repository on an approximately two-minute schedule. The `Trigger Evidence` stage prints the build cause and reports:

```text
SCM_POLLING_TRIGGER_CONFIRMED=true
```

when Jenkins identifies the cause as an SCM polling trigger. A manually started build should report `false`; do not treat a manual build as proof of SCM polling.

For the repeatable test and screenshot checklist, see [Jenkins SCM Polling and Deployment Evidence](docs/jenkins-polling-test.md).

## Docker Configuration

- **Docker image:** `resolvedesk-jenkins:<BUILD_NUMBER>` and `resolvedesk-jenkins:latest`
- **Container name:** `resolvedesk-jenkins`
- **Port mapping:** `127.0.0.1:3003:3000`
- **Persistent volume:** `resolvedesk-jenkins-data)

The Docker volume preserves ticket data across container replacements.

The Dockerfile defines a HEALTHCHECK that calls the application's `/health` endpoint. During the **Verify** stage, Jenkins waits up to 40 attempts (3 seconds apart) for Docker to report `healthy`. The pipeline fails if the container becomes `unhealthy` or does not reach `healthy` within the wait period.

## Application Endpoints

| Endpoint | Purpose |
|---|---|
| `/` | ResolveDesk dashboard |
| `/health` | Application health check |
| `/api/tickets` | Ticket management API |
| `/api/stats` | Ticket statistics |

Application URL: `http://localhost:3003`

Check the application endpoint:

```bash
curl --fail http://localhost:3003/health
```

Expected response:

```json
{"status":"ok"}
```

Check Docker's health state:

```bash
docker inspect --format='Container={{.Name}} State={{.State.Status}} Health={{.State.Health.Status}} Image={{.Config.Image}}' resolvedesk-jenkins
```

Expected fields: `State=running` and `Health=healthy`.

## Pipeline Execution Results

The repository contains evidence from two earlier successful builds:

| Build | Evidence currently available | Result |
|---|---|---|
| Build #1 | Stage View screenshot shows all stages green; recorded as the initial manual run | SUCCESS |
| Build #2 | Stage View screenshot shows one commit and all stages green; the saved screenshot does not show the trigger cause | SUCCESS |

The existing Build #2 screenshot alone does not prove that SCM polling triggered the build. Use the Polling Log and the new `Trigger Evidence` console output described in [the evidence guide](docs/jenkins-polling-test.md) to verify the trigger on a subsequent run.

## Screenshots

These are the four screenshots currently present in the repository.

### Jenkins Build #1 – Stage View

![Jenkins Build 1 Stage View](screenshots/jenkins-build-1-stage-view.png)

### Jenkins Build #2 – Stage View

![Jenkins Build 2 Stage View](screenshots/jenkins-build-2-stage-view.png)

### Earlier Jenkins Build #2 – Console Output

![Jenkins Build 2 Console Output](screenshots/jenkins-build-2-console-output.png)

This is a historical console capture from before the Docker-health wait was added. It shows the application health endpoint responding, but Docker was still reporting `starting` at the moment shown. It is not evidence of Docker `healthy`.

### ResolveDesk Dashboard

![ResolveDesk Dashboard](screenshots/resolvedesk-dashboard.png)

### New evidence to capture after running the updated pipeline

Add these real screenshots to `screenshots/` after completing the checks in [the evidence guide](docs/jenkins-polling-test.md):

| Screenshot filename | Required evidence |
|---|---|
| `docker-container-healthy.png` | RHEL terminal output showing the container is `running` and Docker health is `healthy` |
| `jenkins-scm-polling-log.png` | Jenkins Polling Log showing a GitHub change was detected |
| `jenkins-scm-trigger-console.png` | Jenkins Console Output showing the SCM change cause and `SCM_POLLING_TRIGGER_CONFIRMED=true` |

These three captures are not yet in the repository. They should only be added after the corresponding checks have actually passed.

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
  --restart unless-stopped \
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
- Automated testing with Jest
- Docker image creation and tagging
- Container deployment on RHEL
- Persistent Docker volumes
- Application and Docker health verification
- CI/CD troubleshooting

## Repository

GitHub: https://github.com/Arunkrishna02/resolvedesk-jenkins-cicd

## Internship

**Organization:** Elevate Labs  
**Program:** DevOps Internship  
**Task:** Task 2 – Create a Simple Jenkins Pipeline for CI/CD

---

Developed as a hands-on DevOps learning project.
