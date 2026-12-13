# Jenkins SCM Polling and Deployment Evidence

This guide records how to verify that Jenkins detects a GitHub change through SCM polling and that the deployed Docker container reaches the `healthy` state.

## Pipeline configuration

The Jenkinsfile contains:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Jenkins polls the configured source repository on an approximately two-minute schedule. The exact minute is spread by Jenkins' `H` value.

The `Trigger Evidence` stage prints the build cause to the Jenkins console:

- `BUILD_CAUSE_CLASS=...`
- `BUILD_CAUSE_DESCRIPTION=...`
- `SCM_POLLING_TRIGGER_CONFIRMED=true` when Jenkins reports an SCM polling cause.

A manually started build should normally print `SCM_POLLING_TRIGGER_CONFIRMED=false`. That is diagnostic output, not a pipeline failure.

## Test SCM polling

1. Push the updated Jenkinsfile to the branch configured in the Jenkins job (this project uses `main`).
2. Run the job once so Jenkins loads the updated Declarative Pipeline trigger configuration.
3. After that run finishes, make a small, harmless change in the repository, commit it, and push it to `main`. Do not click **Build Now** for this test.
4. Wait for the next SCM polling cycle (approximately two minutes).
5. Open the Jenkins job's **Git Polling Log** / **Polling Log** and confirm that Jenkins detected a change.
6. Open the resulting build's **Console Output**. Near the beginning, look for a cause such as `Started by an SCM change`. In the `Trigger Evidence` stage, confirm that the console prints `SCM_POLLING_TRIGGER_CONFIRMED=true`.

### Screenshots to save

Save these genuine captures in the repository's `screenshots/` directory:

| Filename | What the screenshot must show |
|---|---|
| `jenkins-scm-polling-log.png` | Jenkins Polling Log showing the repository change was detected |
| `jenkins-scm-trigger-console.png` | Console Output showing the SCM change cause and `SCM_POLLING_TRIGGER_CONFIRMED=true` |

Do not label a manually started build as an SCM-triggered build. A green Stage View alone does not prove what triggered the build.

## Verify Docker health

The Jenkins `Verify` stage first calls the application's `/health` endpoint, then checks Docker's own health status. It waits for up to 40 attempts (3 seconds between attempts) for the container to report `healthy`. The pipeline fails if the container becomes `unhealthy` or never becomes `healthy`.

After a successful build, run this on the RHEL machine hosting Docker:

```bash
docker inspect --format='Container={{.Name}} State={{.State.Status}} Health={{.State.Health.Status}} Image={{.Config.Image}}' resolvedesk-jenkins
```

Expected status fields:

- `State=running`
- `Health=healthy`

You can also display the container in a table:

```bash
docker ps --filter 'name=resolvedesk-jenkins' --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
```

Save a screenshot of the terminal output as:

`screenshots/docker-container-healthy.png`

The Jenkins console should also contain a line similar to:

```text
DOCKER_HEALTH_STATUS=healthy
```

The exact image tag and build number will vary between runs.

## Troubleshooting

If Docker remains in `starting`:

1. Wait for the next Docker health-check probe.
2. Inspect the recent health-check results:

   ```bash
   docker inspect --format '{{json .State.Health.Log}}' resolvedesk-jenkins
   ```

3. Review the application logs:

   ```bash
   docker logs resolvedesk-jenkins
   ```

If Docker reports `unhealthy`, check that the application is listening on port `3000` inside the container and that `/health` returns a successful response.

## Evidence integrity

Only add screenshots after the corresponding test has actually passed. A screenshot showing the application endpoint returning `{"status":"ok"}` is useful, but it does not by itself prove that Docker reports `healthy`. Likewise, a successful Jenkins Stage View does not by itself prove SCM polling was the trigger.
