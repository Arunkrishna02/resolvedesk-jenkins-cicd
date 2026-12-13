# ResolveDesk – Jenkins CI/CD Task 2 Interview Questions

These questions are based on the ResolveDesk Jenkins pipeline in this repository and are intended for a fresher-level DevOps interview.

## Project and CI/CD fundamentals

### 1. Explain your ResolveDesk project.

ResolveDesk is a Node.js and Express-based IT Helpdesk Ticket Management System. I integrated it with Jenkins to automate source-code checkout, dependency installation, Jest tests, Docker image creation, container deployment, and health verification.

### 2. What was the objective of Task 2?

The objective was to create a simple Jenkins CI/CD pipeline that automates the application build, testing, Docker deployment, and verification process.

### 3. What is CI/CD?

- **Continuous Integration (CI):** Frequently integrating code changes and automatically building and testing them.
- **Continuous Delivery/Deployment (CD):** Preparing or automatically releasing validated application changes to an environment.

In this project, Jenkins performs automated testing and deploys the application in a Docker container.

### 4. Why did you use Jenkins?

Jenkins is an automation server that can run repeatable build, test, and deployment steps. I used it to define the workflow as code in a Jenkinsfile and execute the pipeline whenever the repository changes are detected.

### 5. What is a Jenkinsfile?

A Jenkinsfile is a text file that defines a Jenkins pipeline as code. This project uses a Declarative Pipeline stored in the root of the GitHub repository.

### 6. What is the difference between Declarative and Scripted Pipeline?

Declarative Pipeline uses a structured syntax with sections such as `pipeline`, `agent`, `stages`, and `steps`. Scripted Pipeline uses Groovy code more directly and offers more flexibility. I used Declarative Pipeline because its structure is easier to read and maintain for this task.

## Pipeline stages and Jenkins configuration

### 7. Explain the stages in your Jenkinsfile.

1. **Checkout:** Retrieves the source code using `checkout scm`.
2. **Trigger Evidence:** Prints the build cause and identifies whether Jenkins reports an SCM polling trigger.
3. **Install Dependencies:** Checks the Node.js version and runs `npm ci`.
4. **Test:** Runs the automated Jest tests using `npm test`.
5. **Build:** Builds Docker images tagged with the Jenkins build number and `latest`.
6. **Deploy:** Replaces the previous application container and starts the new one.
7. **Verify:** Checks the application's health endpoint and waits for Docker to report `healthy`.

### 8. What does `checkout scm` do?

It checks out the source code from the source-control repository configured for the Jenkins job. It avoids hardcoding the repository URL in the pipeline step.

### 9. Why is `skipDefaultCheckout()` used?

It disables Jenkins' automatic default checkout so that the pipeline can perform an explicit checkout in the named **Checkout** stage. This makes the checkout step visible in the Stage View.

### 10. What is SCM polling?

SCM polling means Jenkins periodically checks the configured source repository for new commits. This project uses:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

The schedule asks Jenkins to poll approximately every two minutes.

### 11. What is the difference between SCM polling and a webhook?

With SCM polling, Jenkins checks the repository on a schedule. With a webhook, the source-control platform sends an event to Jenkins when a change occurs. This project is configured for SCM polling; it does not depend on a GitHub webhook.

### 12. How can you prove that a build was triggered by SCM polling?

Check the Jenkins Polling Log for a detected repository change and inspect the resulting build's Console Output. The pipeline also prints the build cause and sets `SCM_POLLING_TRIGGER_CONFIRMED=true` when Jenkins reports an SCM polling cause. A manual build should not be described as an SCM-triggered build.

### 13. Why do you use `npm ci` instead of `npm install` in the pipeline?

`npm ci` installs dependencies from the lockfile and is designed for clean, repeatable CI installations. It also fails if the package manifest and lockfile are inconsistent.

### 14. Why does the pipeline check the Node.js version?

The project's package configuration requires Node.js 22.9.0 or newer within the 22.x major version. The pipeline checks this requirement before installing dependencies so that an incompatible Jenkins agent fails early with a clear message.

### 15. What does `disableConcurrentBuilds()` do?

It prevents two builds of this job from running concurrently. This is useful because both builds would otherwise try to replace and deploy the same container name and use the same host port.

### 16. Why are `timeout` and `buildDiscarder` configured?

- `timeout` stops a pipeline that runs longer than the configured 15 minutes.
- `buildDiscarder(logRotator(numToKeepStr: '10'))` limits the retained build history to the most recent ten builds.

## Docker and deployment

### 17. What is the difference between a Docker image and a container?

A Docker image is the packaged template containing the application and its runtime dependencies. A container is a running instance created from that image.

### 18. Why does the pipeline tag the image with the build number?

The build-number tag makes each image identifiable and helps trace a deployed image back to a Jenkins build. The `latest` tag is also updated to refer to the most recently built image.

### 19. Explain the port mapping used in this project.

The pipeline maps `127.0.0.1:3003` on the RHEL host to port `3000` inside the container. The application can therefore be accessed locally at `http://localhost:3003`.

### 20. Why is a Docker volume used?

The named volume `resolvedesk-jenkins-data` is mounted at `/app/data`. It keeps application data outside the replaceable container, so ticket data can persist when a new container is deployed.

### 21. What is a Docker HEALTHCHECK?

A Docker HEALTHCHECK periodically runs a command inside the container to determine whether the application is healthy. In this project, the Dockerfile uses Node.js to request the application's local `/health` endpoint.

### 22. What is the difference between the application's `/health` endpoint and Docker's health status?

The `/health` endpoint is an HTTP response provided by the Node.js application. Docker's health status is the result of the configured HEALTHCHECK probes. The pipeline checks both: it calls the endpoint and then waits until Docker reports `healthy`.

### 23. How do you check the container's health manually?

I use:

```bash
docker inspect --format='Container={{.Name}} State={{.State.Status}} Health={{.State.Health.Status}}' resolvedesk-jenkins
```

I expect the container state to be `running` and its health to be `healthy`.

## Troubleshooting and practical understanding

### 24. What happens if a Jest test fails?

The **Test** stage exits with a non-zero status, so the pipeline stops before building and deploying a new Docker image. Jenkins marks the build as failed.

### 25. What happens if the Docker health check does not become healthy?

The **Verify** stage waits for a limited period. If Docker reports `unhealthy` or does not reach `healthy` before the timeout, the stage fails and the pipeline's failure handler prints the container logs.

### 26. What does the `post` section do?

The `post` section runs actions after the stages finish. This pipeline prints a success message after a successful deployment, prints container logs on failure, and always prints a final completion message.

### 27. What would you check if the container does not start?

I would check:

```bash
docker ps -a
docker logs resolvedesk-jenkins
docker inspect resolvedesk-jenkins
ss -lntp
```

I would also confirm that port 3003 is available, the Docker image was built successfully, and the application starts correctly inside the container.

### 28. Does this pipeline publish the image to Docker Hub?

No. The current pipeline builds the Docker image locally on the Jenkins agent and deploys it to the same Docker host. Publishing to a remote registry is not part of the current implementation.

## Short project explanation for an interview

"I developed ResolveDesk, a Node.js-based helpdesk ticket management application, and created a Jenkins Declarative Pipeline for CI/CD. The pipeline checks out the code from GitHub, validates the Node.js version, installs dependencies, runs Jest tests, builds a Docker image, deploys the container, and verifies both the application health endpoint and Docker health status. I also configured Jenkins SCM polling so repository changes can trigger the pipeline automatically."
