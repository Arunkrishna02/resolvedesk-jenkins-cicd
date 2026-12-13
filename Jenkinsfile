pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'resolvedesk-jenkins'
        CONTAINER_NAME = 'resolvedesk-jenkins'
        VOLUME_NAME = 'resolvedesk-jenkins-data'
        HOST_PORT = '3003'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Trigger Evidence') {
            steps {
                script {
                    def causes = currentBuild.getBuildCauses()

                    if (causes.isEmpty()) {
                        echo 'BUILD_CAUSE_CLASS=unknown'
                        echo 'BUILD_CAUSE_DESCRIPTION=Jenkins did not return a build cause.'
                    } else {
                        causes.each { cause ->
                            echo "BUILD_CAUSE_CLASS=${cause['_class'] ?: 'unknown'}"
                            echo "BUILD_CAUSE_DESCRIPTION=${cause['shortDescription'] ?: 'unavailable'}"
                        }
                    }

                    def scmPollingTriggered = causes.any { cause ->
                        (cause['_class'] ?: '').contains('SCMTriggerCause')
                    }

                    echo "SCM_POLLING_TRIGGER_CONFIRMED=${scmPollingTriggered}"
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Checking the required Node.js version and installing dependencies...'
                sh '''
                    node --version
                    npm --version

                    node -e "const [major, minor] = process.versions.node.split('.').map(Number); if (major !== 22 || minor < 9) { console.error('Required Node.js >=22.9.0 <23.0.0; found ' + process.version); process.exit(1); } console.log('Node.js engine requirement satisfied: ' + process.version);"

                    npm ci
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running automated tests...'
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image...'
                sh '''
                    docker build \
                        -t "$IMAGE_NAME:$BUILD_NUMBER" \
                        -t "$IMAGE_NAME:latest" .
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying ResolveDesk...'
                sh '''
                    docker volume create "$VOLUME_NAME"

                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker rm -f "$CONTAINER_NAME"
                    fi

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        -p "127.0.0.1:$HOST_PORT:3000" \
                        -e SEED_DEMO=true \
                        -v "$VOLUME_NAME:/app/data" \
                        "$IMAGE_NAME:$BUILD_NUMBER"
                '''
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying the application endpoint and Docker health status...'
                sh '''
                    set -eu

                    curl --fail \
                        --show-error \
                        --retry 15 \
                        --retry-all-errors \
                        --retry-delay 3 \
                        --max-time 5 \
                        "http://127.0.0.1:$HOST_PORT/health"

                    echo
                    echo 'Waiting for Docker HEALTHCHECK to report healthy...'

                    for attempt in $(seq 1 40); do
                        health_status="$(docker inspect --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}missing{{end}}' "$CONTAINER_NAME" 2>/dev/null || printf 'not-found')"

                        echo "DOCKER_HEALTH_CHECK_ATTEMPT=$attempt/40 DOCKER_HEALTH_STATUS=$health_status"

                        if [ "$health_status" = "healthy" ]; then
                            docker inspect --format='CONTAINER={{.Name}} STATE={{.State.Status}} DOCKER_HEALTH_STATUS={{.State.Health.Status}} IMAGE={{.Config.Image}}' "$CONTAINER_NAME"
                            docker ps --filter "name=$CONTAINER_NAME" --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}'
                            exit 0
                        fi

                        if [ "$health_status" = "unhealthy" ] || [ "$health_status" = "missing" ] || [ "$health_status" = "not-found" ]; then
                            echo "Docker health check failed: $health_status"
                            docker logs "$CONTAINER_NAME" || true
                            exit 1
                        fi

                        sleep 3
                    done

                    echo 'Timed out waiting for Docker health status to become healthy.'
                    docker inspect "$CONTAINER_NAME" || true
                    docker logs "$CONTAINER_NAME" || true
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'ResolveDesk deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Checking container logs...'
            sh 'docker logs "$CONTAINER_NAME" || true'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
