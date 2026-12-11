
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

        stage('Install Dependencies') {
            steps {
                sh '''
                    node --version
                    npm --version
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
                echo 'Verifying application health...'
                sh '''
                    curl --fail \
                        --show-error \
                        --retry 15 \
                        --retry-all-errors \
                        --retry-delay 3 \
                        --max-time 5 \
                        "http://127.0.0.1:$HOST_PORT/health"

                    docker ps --filter "name=$CONTAINER_NAME"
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

